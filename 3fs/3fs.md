# 3FS 技术学习笔记

源码基线为 DeepSeek 官方 `deepseek-ai/3FS` 的 `main`，提交 [`e23f2af4a0c39a4270888737a35a7327a5e59a5d`][3fs-version]（2026-11-28，检出点无 release tag）。核对日期为 2026-12-01。**源码**表示在该提交核对的行为，**官方披露**表示文档、论文或生产问答的陈述，**推演**表示设计建议或待实测假设。第 14 章集中索引源码。C++ 示例以 Linux 上已构建的 3FS 库和可用的 3FS 挂载为运行前提。

## 1. 项目背景与设计目标

3FS（Fire-Flyer File System）是面向 AI 训练和推理的并行分布式文件系统。它把 SSD 和网络带宽作为共享资源提供给计算节点，应用使用统一目录和文件接口。训练数据读取往往是跨样本的小块随机访问，checkpoint 则是多进程的大块并行读写。推理前缀缓存还会出现突发批量读、后台写回和回收流量并存的情况。[项目 README][readme] · [Fire-Flyer AI-HPC 论文][paper]

主要设计取舍是把命名空间事务放在 Meta 与事务 KV 层，把文件数据条带化到多个复制链，让客户端直接找存储服务。FUSE 提供低改造成本的入口，USRBIO 允许性能敏感的应用显式管理共享缓冲区、批次与在途 I/O。链式复制使读流量可在健康副本间分散，同时增加写放大和逐跳提交成本。[官方设计笔记][design]

## 2. 整体架构

```mermaid
flowchart LR
    APP[计算节点应用]
    K[Linux VFS 与 FUSE]
    U[USRBIO 共享 Iov 与 Ior]
    F[FUSE daemon 与客户端]
    M[Meta 服务]
    G[Mgmtd 主实例]
    D[(FoundationDB)]
    H[Storage 链头]
    R[Storage 后续副本]
    S[(本地 NVMe)]
    APP -->|POSIX| K --> F
    APP -->|批量数据 I/O| U --> F
    F -->|命名空间与布局| M --> D
    F -->|获取路由| G
    M -->|心跳| G
    H -->|心跳| G
    R -->|心跳| G
    F -->|写入或读取| H
    F -->|读取| R
    H -->|转发写入| R
    H --> S
    R --> S
```

| 组件 | 主要职责 |
| --- | --- |
| Mgmtd | 管理员配置、主实例与成员管理、心跳、发布带版本的链和路由视图 |
| Meta | 目录项、inode、权限、文件布局、写会话及文件长度处理，持久状态由事务 KV 保存 |
| Storage | 管理本地 target，执行 chunk 读写、复制、同步与介质 I/O |
| FUSE 客户端 | 响应 POSIX 文件操作，处理本机 USRBIO Ring，按布局把数据请求拆分并发送到 Storage |

控制路径传递目录、布局、成员和版本信息。典型数据路径在打开文件后由客户端计算 chunk 与 chain，直接向 Storage 发送读写请求。文件长度刷新、截断和写会话仍可能涉及 Meta。官方部署支持多个 Mgmtd 实例，由主实例负责更新链配置，其他实例提供接管能力。[官方设计笔记][design] · [Mgmtd 路由源码][mgmt-route] · [客户端数据请求拆分][piov]

## 3. 核心 API 与编程模型

### 3.1 POSIX 与 USRBIO 的分工

已挂载的 3FS 可通过 `open`、`pread`、`pwrite`、`fsync`、`close` 读写，通过 `stat`、`mkdir`、`rename`、`unlink` 操作命名空间。偏移型接口适用于手动分配文件区间。跨多个写操作的发布可用同一挂载点内的“先写临时路径并检查完成，再 rename”组织。活跃写文件的长度刷新与删除语义见第 5 章。USRBIO 保留 POSIX 的打开、关闭和元数据操作，为数据读取与写入提供异步入口。[官方设计笔记][design] · [FUSE 操作实现][fuse-ops]

### 3.2 USRBIO API 与参数

| 接口 | 调用约定 |
| --- | --- |
| `hf3fs_iovcreate` / `hf3fs_iovdestroy` | Iov 是数据共享缓冲区，调用方分配结构体，库管理创建所得的映射。`block_size=0` 使用单块，指定非零值时单条 I/O 的缓冲区区间须落在同一注册块内。`numa=-1` 使用默认位置，显式指定可配合 CPU/NIC 亲和性调优。 |
| `hf3fs_iorcreate4` / `hf3fs_iordestroy` | Ior 管理请求与完成队列。`entries` 指定请求容量规模，`for_read` 固定方向。`io_depth` 控制后台批处理，`timeout` 单位为毫秒。挂载点用于选择 3FS 实例。 |
| `hf3fs_reg_fd` / `hf3fs_dereg_fd` | 注册成功返回 `<=0` 的句柄，失败返回正 `errno`。`prep_io` 接受原 fd 或返回的句柄。使用原 fd 注销，随后 `close`。 |
| `hf3fs_prep_io` | 填入方向、Iov 内地址、fd、显式文件偏移、长度与 `userdata`，成功返回 slot index，负值为错误，`-EAGAIN` 表示 Ring 背压。 |
| `hf3fs_submit_ios` | 唤醒 daemon 的提示。`prep_io` 成功时请求就已发布，daemon 可能在 `submit` 前处理。 |
| `hf3fs_wait_for_ios` | 取回完成条数，负值为 API 层错误。可返回少于预期的条数，调用者继续收割。`abs_timeout` 是 `CLOCK_REALTIME` 的绝对时间，`nullptr` 表示没有调用方期限。 |
| `hf3fs_cqe` | `index` 对应请求槽位，`userdata` 原样返回，`result` 为读写字节数或负的 I/O 状态。上层须检查每条完成，识别短读、短写与失败。 |

**源码**。`io_depth=0` 按可用请求和 CQ 容量尽快处理。正值要求凑齐固定批量，尾批不足会等到新请求，即使调用 `submit`。负值限制单批大小为其绝对值，正 `timeout` 允许等待凑批，零表示无需等待凑齐。按 `-EAGAIN` 做背压并及时回收 CQE。默认 `flags=0`，开启 `HF3FS_IOR_ALLOW_READ_UNCOMMITTED` 会改变读取语义，`HF3FS_IOR_FORBID_READ_HOLES` 禁止为稀疏洞补零。`hf3fs_iorcreate4` 的签名没有 `priority` 参数。API 网页的销毁函数签名有笔误，以头文件中的 `hf3fs_iordestroy` 为准。[USRBIO API 文档][api-doc] · [公开头文件][api-h] · [API 实现][api-impl] · [Ring 调度][ior]

### 3.3 资源生命周期与并发

```mermaid
flowchart LR
    A[open 文件] --> B[注册 fd 并创建 Iov 与 Ior]
    B --> C[占用独立缓冲区槽并准备请求]
    C --> D[通知 daemon]
    D --> E[循环收割 CQE]
    E --> F[消费结果并归还槽位]
    F -->|下一批| C
    F -->|所有请求结束| G[注销 fd 并关闭文件]
    G --> H[销毁 Ior 与 Iov]
```

- **每个 Ring 一个生产者、一个消费者。** 同一线程可同时承担两种角色，也可一个线程做 `prep/submit`、另一个线程做 `wait`。两侧交接缓冲区所有权时需要应用自己的同步。多个工作线程可以各用一组 Ring/Iov，读写则用不同 Ring。Ring 之间和批次之间不应依赖完成顺序，要用 `userdata` 或受控的 slot 映射识别请求。
- **从 `prep` 成功到收到对应 CQE，写源缓冲区保持不变，读目标缓冲区留给 I/O。** 指针、标签对象、Iov、Ior 和文件注册均须活到最后一次完成。`wait` 返回超时或空批不表示请求已取消，公开头文件没有独立的取消 API。部分入队失败时仍要收割已入队部分。
- **文件生命周期和地址独立管理。** 相同 fd 可在其有效期间用于多个 Ring，先协调全部使用者退出，再注销。应用自行分配不重叠的文件写区间。并行读写同一逻辑对象时，如要求读取新值，先等相关写完成并按应用协议发布，跨多 chunk 的一批请求没有事务语义。[公开头文件][api-h] · [USRBIO API 文档][api-doc] · [官方设计笔记][design]

### 3.4 C++ 示例一　POSIX 写入、同步、重新按偏移读取

在 Linux 上把代码另存为 `posix_3fs.cc`，用 `c++ -std=c++17 posix_3fs.cc -o posix_3fs` 编译。传入 3FS 挂载点内尚不存在的文件路径。例程保留生成的样本文件。

```cpp
#include <cerrno>
#include <cstdio>
#include <cstring>
#include <fcntl.h>
#include <unistd.h>

int main(int argc, char** argv) {
    if (argc != 2) return 2;
    int fd = open(argv[1], O_WRONLY | O_CREAT | O_EXCL | O_CLOEXEC, 0600);
    if (fd < 0) { std::perror("open write"); return 1; }

    const char payload[] = "3FS POSIX example\n";
    const size_t size = sizeof(payload) - 1;
    for (size_t done = 0; done < size;) {
        const auto n = pwrite(fd, payload + done, size - done, done);
        if (n < 0 && errno == EINTR) continue;
        if (n <= 0) { std::fputs("pwrite failed\n", stderr); close(fd); return 1; }
        done += static_cast<size_t>(n);
    }
    int synced;
    do { synced = fsync(fd); } while (synced < 0 && errno == EINTR);
    const int closed = close(fd);
    if (synced < 0 || closed < 0) { std::fputs("fsync/close failed\n", stderr); return 1; }

    fd = open(argv[1], O_RDONLY | O_CLOEXEC);
    if (fd < 0) { std::perror("open read"); return 1; }
    char buf[sizeof(payload)]{};
    for (size_t done = 0; done < size;) {
        const auto n = pread(fd, buf + done, size - done, done);
        if (n < 0 && errno == EINTR) continue;
        if (n <= 0) { std::fputs("pread failed or EOF\n", stderr); close(fd); return 1; }
        done += static_cast<size_t>(n);
    }
    if (close(fd) < 0 || std::memcmp(buf, payload, size) != 0) return 1;
    return std::fwrite(buf, 1, size, stdout) == size ? 0 : 1;
}
```

### 3.5 C++ 示例二　从异步批量写入到前缀块加载

下面是一个完整的样例程序。主线程用**写 Ring**向两个新文件发同一批请求，写完后 `fsync` 并关闭。每个读线程拥有自己的**读 Ring 和 Iov**，先读单块，再跨两个文件按非顺序偏移读三个块。`Block` 模拟业务索引解析出的 `(文件, 偏移, 预期内容)`，示例中的 `memset`、逐字节校验可以换成真实 KV 块编解码和校验。`reap` 之前可以处理不会访问在途槽位的其他工作。

在 Linux 上另存为 `usrbio_3fs.cc`。`THREE_FS` 指向已构建的官方源码树，`MOUNT` 指向实际挂载点，传入两个尚不存在的样本路径，且两者须与 Iov/Ior 属于同一挂载。

```bash
c++ -std=c++20 -O2 -pthread -I"$THREE_FS/src/lib/api" usrbio_3fs.cc \
  -L"$THREE_FS/build/src/lib/api" -Wl,-rpath,"$THREE_FS/build/src/lib/api" \
  -lhf3fs_api_shared -o usrbio_3fs
./usrbio_3fs "$MOUNT" "$MOUNT/kv-demo-a.bin" "$MOUNT/kv-demo-b.bin"
```

```cpp
#include <hf3fs_usrbio.h>

#include <algorithm>
#include <array>
#include <cerrno>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <exception>
#include <fcntl.h>
#include <span>
#include <stdexcept>
#include <string>
#include <thread>
#include <unistd.h>

constexpr size_t kBlock = 4096;
constexpr int kSlots = 8;

void check(int status, const char* operation) {
    if (status != 0) {
        throw std::runtime_error(std::string(operation) + ": " + std::to_string(status));
    }
}

struct File {
    int fd = -1;
    bool registered = false;

    File(const char* path, bool reading) {
        const int mode = reading ? O_RDONLY : O_WRONLY | O_CREAT | O_EXCL;
        fd = open(path, mode | O_CLOEXEC, 0600);
        if (fd < 0) check(errno, "open");
        const int handle = hf3fs_reg_fd(fd, 0);
        if (handle > 0) {
            close(fd);
            check(handle, "hf3fs_reg_fd");
        }
        registered = true;
    }

    File(const File&) = delete;
    File& operator=(const File&) = delete;
    ~File() { closeFile(); }

    int closeFile() {
        if (fd < 0) return 0;
        if (registered) hf3fs_dereg_fd(fd);
        const int status = close(fd) < 0 ? errno : 0;
        fd = -1;
        return status;
    }

    void sync() const {
        int result;
        do { result = fsync(fd); } while (result < 0 && errno == EINTR);
        if (result < 0) check(errno, "fsync");
    }
};

struct Block {
    int fd;
    size_t offset;
    uint8_t value;
};

struct Queue {
    hf3fs_ior ring{};
    hf3fs_iov data{};
    const bool reading;
    int pending = 0;
    std::span<const Block> active;

    Queue(const char* mount, bool read) : reading(read) {
        check(hf3fs_iorcreate4(&ring, mount, kSlots + 1, read, 0, 0, -1, 0), "iorcreate4");
        const int status = hf3fs_iovcreate(&data, mount, kSlots * kBlock, 0, -1);
        if (status != 0) {
            hf3fs_iordestroy(&ring);
            check(status, "iovcreate");
        }
    }

    Queue(const Queue&) = delete;
    Queue& operator=(const Queue&) = delete;
    ~Queue() {
        if (pending != 0) unreaped(0);
        hf3fs_iordestroy(&ring);
        hf3fs_iovdestroy(&data);
    }

    [[noreturn]] static void unreaped(int status) {
        std::fprintf(stderr, "cannot safely release in-flight I/O (%d)\n", status);
        std::_Exit(EXIT_FAILURE);
    }

    int reap() {
        std::array<hf3fs_cqe, kSlots> events{};
        int failure = 0;
        while (pending > 0) {
            const int n = hf3fs_wait_for_ios(&ring, events.data(), pending, 1, nullptr);
            if (n == -EINTR) continue;
            if (n < 0) unreaped(n);
            for (int i = 0; i < n; ++i) {
                const auto& event = events[i];
                const auto* block = static_cast<const Block*>(event.userdata);
                const auto slot = block - active.data();
                const auto* begin = data.base + slot * kBlock;
                if (event.result != static_cast<int64_t>(kBlock)) {
                    std::fprintf(stderr, "I/O slot %d, offset %zu, result %lld\n",
                                 event.index, block->offset, static_cast<long long>(event.result));
                    failure = EIO;
                } else if (reading && !std::all_of(begin, begin + kBlock,
                                                   [block](uint8_t b) { return b == block->value; })) {
                    failure = EIO;
                }
            }
            pending -= n;
        }
        active = {};
        return failure;
    }

    void enqueue(std::span<const Block> blocks) {
        if (pending || blocks.empty() || blocks.size() > kSlots) {
            throw std::invalid_argument("invalid batch size or unfinished batch");
        }
        active = blocks;
        int prepFailure = 0;
        for (size_t i = 0; i < blocks.size(); ++i) {
            const auto& block = blocks[i];
            auto* buf = data.base + i * kBlock;
            if (!reading) std::memset(buf, block.value, kBlock);
            const int index = hf3fs_prep_io(&ring, &data, reading, buf, block.fd,
                                            block.offset, kBlock, &block);
            if (index < 0) { prepFailure = index; break; }
            ++pending;
        }
        const int submitFailure = pending ? hf3fs_submit_ios(&ring) : 0;
        if (prepFailure || submitFailure) {
            reap();
            check(prepFailure ? prepFailure : submitFailure, "prep/submit");
        }
    }
};

int main(int argc, char** argv) {
    if (argc != 4) {
        std::fprintf(stderr, "usage: %s MOUNT NEW_FILE_A NEW_FILE_B\n", argv[0]);
        return 2;
    }
    try {
        {
            File a(argv[2], false), b(argv[3], false);
            Queue writer(argv[1], false);
            const std::array writes{Block{a.fd, 0, 0x11}, Block{a.fd, kBlock, 0x22},
                                    Block{b.fd, 0, 0x33}};
            writer.enqueue(writes);
            check(writer.reap(), "batch write");
            a.sync();
            b.sync();
            check(a.closeFile(), "close A");
            check(b.closeFile(), "close B");
        }

        std::array<std::exception_ptr, 2> errors{};
        auto load = [&](size_t worker) {
            try {
                File a(argv[2], true), b(argv[3], true);
                Queue reader(argv[1], true);
                const std::array one{Block{a.fd, 0, 0x11}};
                reader.enqueue(one);
                check(reader.reap(), "single read");

                const std::array blocks{Block{b.fd, 0, 0x33}, Block{a.fd, kBlock, 0x22},
                                        Block{a.fd, 0, 0x11}};
                reader.enqueue(blocks);
                check(reader.reap(), "load prefix blocks");
                check(a.closeFile(), "close A");
                check(b.closeFile(), "close B");
            } catch (...) {
                errors[worker] = std::current_exception();
            }
        };
        {
            std::jthread first(load, size_t{0});
            std::jthread second(load, size_t{1});
        }
        for (const auto& error : errors) if (error) std::rethrow_exception(error);
        std::puts("3FS USRBIO read/write verified");
        return 0;
    } catch (const std::exception& error) {
        std::fprintf(stderr, "%s\n", error.what());
        return 1;
    }
}
```

示例采用固定小窗口和每批排空策略。遇到无法继续收割的 API 错误时，示例退出进程，避免在未确认完成时主动销毁 Iov 或重新使用槽位。服务端应用可以把入队和完成长期流水化，在 `-EAGAIN` 后收割再重试，并在自身超时后将等待用户结果与最终资源回收分开。多文件并行写用一个 Ring 可以批量发送，多个业务线程反复提交时可根据 CPU 与 NUMA 分区建立多 Ring。把 I/O 粒度、Ring 数、有效队列深度和批超时作为独立变量，以第 10 章的 fio 与业务负载验证。[共享库构建目标][api-cmake] · [官方 fio USRBIO 引擎][fio]

## 4. 部署形态

```mermaid
flowchart TB
    subgraph Compute[计算节点池]
        A[训练与推理进程]
        F[hf3fs_fuse_main 与挂载点]
        A --- F
    end
    subgraph Control[控制与元数据服务]
        M[meta_main 多实例]
        G[mgmtd_main 主与候选]
        D[(FoundationDB)]
        M --- D
        G --- D
    end
    subgraph Storage[存储节点池]
        S[storage_main 实例]
        X[(NVMe 路径与多个 target)]
        S --- X
    end
    F -->|文件元数据| M
    F -->|获取路由| G
    F -->|数据 RDMA| S
    S -->|心跳| G
    C[monitor_collector_main] --> H[(ClickHouse 指标)]
```

**官方部署顺序。** 按 README 锁定子模块并构建 Linux 二进制，验证各节点的 IB/RoCE 连通性（如 `ib_write_bw`），准备 FoundationDB、对应版本的客户端库和 `fdb.cluster`。官方监控示例使用独立的 collector 与 ClickHouse。配置集群 ID、NodeID、RDMA 地址、磁盘路径和认证，再依次初始化 Mgmtd、启动 Meta 与 Storage、建立管理用户、创建 target，最后用 `upload-chains`、`upload-chain-table` 发布链和表，启动计算节点的 FUSE 客户端。Setup Guide 的示例为 5 个存储节点、每节点 16 块 SSD、每盘 6 个 target、每链 3 副本。指南中的 XFS 格式化命令用于空实验盘，执行会清除所选设备上的现有文件系统。挂载后先做普通文件读写，再跑 USRBIO 与 fio。节点、链及链表可分别用 `list-nodes`、`list-chains`、`list-chain-tables` 核对。[部署指南][setup] · [示例配置][configs] · [放置工具][placement]

**扩缩容。** 扩 Meta 通常是增加在线实例和请求处理能力，FoundationDB 的事务冲突及容量仍是共享约束。扩 Storage 先增加可用 target，再由放置工具及管理员布置链、上传链表，并让新布局用于所需目录或文件。旧 inode 持有链表版本，上传新表本身不会重写旧文件的布局。对现有链做成员更换时，要跟踪同步状态及新增流量。缩容需先确认现有文件布局仍可由保留的链提供服务，观察副本健康、同步完成与空间水位再下线。批量旧文件迁移和自动再均衡的覆盖范围留作第 13 章的验证项。[官方设计笔记][design] · [链表更新][set-chain] · [文件布局][schema]

## 5. 元数据管理与数据寻址

### 5.1 FoundationDB 与文件会话

**官方设计与源码。** inode 保存权限、所有者、时间戳及文件类型专属字段。文件 inode 带长度和布局，目录 inode 带父目录及默认布局，符号链接保存目标路径。目录项按父 inode 和名字建立键，目录列表可做前缀范围扫描。设计笔记用 `INOD` 和 `DENT` 描述两类键。创建、链接、删除和 rename 等元数据变化在事务内执行，事务冲突会重试。FoundationDB 保存的是文件系统命名空间元数据，Storage 的 RocksDB 索引负责另一层的本地 chunk 定位。[官方设计笔记][design] · [Inode][inode] · [目录项][dir-entry] · [Rename][rename] · [事务重试][transaction]

设计笔记记录，只读打开不建立持久写会话，写打开会跟踪会话并推迟有活跃写者的文件回收。文件活跃写入时，inode 长度由客户端报告等机制逐步刷新，`fsync/close` 可走精确长度处理。读取仍在增长的文件时，上层应明确读写同步、长度可见性与发布条件，尤其要区分数据请求完成与路径发布。[官方设计笔记][design] · [Open][open] · [FileSession][file-session] · [会话回收][prune-session]

### 5.2 从字节偏移到物理副本

1. 用文件布局的 `chunkSize` 计算 `chunkIndex = offset / chunkSize` 与 `inChunkOffset = offset % chunkSize`。跨 chunk 的一次请求拆成多个子请求。公开代码中 `File::getChunkId` 为常规文件路径构造 `ChunkId(inodeId, 0, chunkIndex)`，并检查索引是否超出 32 位。
2. 常规 track 0 以 `chunkIndex % stripeSize` 选条带槽位，布局返回 `ChainRef(tableId, tableVersion, chainIndex)`。设计笔记描述文件创建时分配链表的连续区间并用 seed 打散。基线实现还支持显式 chain index 列表，`getChainOfChunk` 从解析后的列表取索引。非零 track 路径另有偏移。
3. 路由视图把逻辑链表项解析成 `ChainId`，再把链解析成带版本的一组 target。写发往当前链头，读选择有读取资格的副本。Storage 用 target 上的本地 chunk 元数据找到数据文件与物理偏移。

例如 chunk 为 1 MiB、条带宽度为 4、解析后的链索引为 `[7, 4, 9, 2]`，读取偏移 `5 MiB + 8 KiB` 时，chunk index 为 5，chunk 内偏移为 8 KiB，槽位为 1，选择表中索引 4。链表版本固定索引映射，链版本随副本成员或状态变化而演进。路由视图还有自身的更新版本，排查陈旧路由时应分别核对这三种版本。[布局与寻址][schema] · [ChainTable][chain-table] · [路由解析][routing] · [PioV][piov]

## 6. USRBIO 高性能 I/O 实现

**官方背景。** 普通 FUSE 数据路径涉及 VFS、内核 FUSE 请求队列与用户态 daemon，复制、唤醒与队列锁会消耗 CPU 和内存带宽。USRBIO 将应用与 daemon 之间的数据和请求控制面放进共享内存，跳过普通 `read/write` 的 FUSE 数据路径。文件操作、共享对象注册以及 Storage 本地 SSD I/O 仍使用各自的内核接口。共享内存减少应用与 daemon 之间的负载拷贝，也可被注册为 RDMA 内存。[官方设计笔记][design] · [API 实现][api-impl] · [共享内存实现][shm]

| 源码环节 | 路径与行为 |
| --- | --- |
| Iov 注册 | 库创建共享内存，并在挂载点下的虚拟目录用 symlink 注册。daemon 的 `IovTable` 根据共享标识映射同一份内存，数据 Iov 注册为网络 I/O 缓冲区，Ring 本身无需对 IB 注册。 |
| 文件映射 | `hf3fs_reg_fd` 用 `statx` 找 inode，保留 dup fd 和访问模式。入队参数携带 inode ID、数据 Iov 标识及缓冲区偏移，无需把应用的 fd 号码交给 daemon 解释。 |
| Ior 与调度 | Ring 共享布局存请求槽、SQE、CQE 和进度。客户端分配槽并发布 SQE，semaphore 提示与周期扫描触发收取。daemon 的 `jobsToProc` 同时看请求数、并行 job 数与可用 CQ 空间，一个 Ring 可并行处理多批。 |
| 执行与完成 | `IoRing::process` 解析 inode、Iov 和缓冲区注册句柄，通过 `PioV` 拆分请求，再经 StorageClient 推给目标。daemon 汇合状态写回 CQE，应用收割后 Ring 槽可复用。 |

源码入口见 [API 实现][api-impl] · [IovTable][iov] · [IoRing][ior] · [Ring 共享布局][ior-h] · [FUSE 的注册入口][fuse-ops] · [后台扫描与工作线程][fuse-clients] · [PioV][piov] · [StorageClientImpl][storage-client]。

```mermaid
sequenceDiagram
    participant A as 应用
    participant Q as 共享 Ior
    participant F as FUSE daemon
    participant S as Storage target
    A->>F: POSIX open，随后库注册 fd
    A->>Q: 写 SQE，附 Iov 标识与偏移
    A-->>F: submit 唤醒提示
    F->>Q: 扫描并领取一批 SQE
    F->>F: 查 inode 和 Iov，切分 chunk 子请求
    F->>S: 批量读 RPC 或链头写 RPC
    alt 读取
        S-->>F: RDMA Write 到共享 Iov
    else 写入
        S->>F: RDMA Read 从共享 Iov 拉取数据
        S->>S: 逐跳复制并提交
    end
    S-->>F: 返回结果
    F->>Q: 生成 CQE
    A->>Q: wait 收割后归还缓冲区
```

## 7. RDMA 网络传输

**源码。** 读 RPC 的地址描述包含客户端注册内存的位置与访问所需信息。Storage 批量读本地 chunk 后，用 RDMA Write 将大块 payload 推入客户端缓冲区，再返回完成状态；写路径由 Storage 用 RDMA Read 从发送方拉取 payload，然后执行本地更新和转发。实现也有 inline 或本地 fast path 等分支。Iov 由 FUSE daemon 映射及注册，Storage 则从自己的已注册 buffer pool 分配。verbs 层的内存区、访问 key 和工作请求独立于应用文件 offset，只有双方用一致的地址与生命周期管理，数据路径才有效。[StorageOperator][storage-op] · [RDMABuf][rdmabuf] · [IovTable][iov]

`IBDevice`、`IBConnect` 和 `IBSocket` 管理设备、连接和 QP/CQ 相关资源。Storage 将多个缓冲区描述加入 RDMA batch，按设备并发限制后提交。读扇出较大时，多 Storage 同时向一个客户端回传会引起 incast。Fire-Flyer 论文公开了 request-to-send 控制，接收方授权一部分发送者开始传输。该机制等待许可会增加单次延迟，但在高并发下可降低拥塞带来的吞吐损失。基线的 `RDMAControl` 与 Storage 读路径有对应实现与配置检查。[IBSocket][ibsocket] · [IBConnect][ibconnect] · [RDMAControl][rdma-control] · [Fire-Flyer AI-HPC 论文 VI-B][paper]

**推演。** 当 I/O 高并发导致 tail latency 升高时，可按 NUMA、数据方向和设备拆指标，依次检查注册与分配等待、RDMA posting 和 completion、传输许可等待及重试。需将业务的主机缓冲区到 HBM 路径单独计时，3FS Iov 被注册为 RDMA 内存仅证明文件数据可进入主机共享区。

## 8. Chunk Engine 与 SSD 存储管理

**源码。** Storage C++ 的 `ChunkEngine` 通过 CXX 桥调用 Rust 引擎。引擎在磁盘的数据文件中保存 chunk 内容，在 RocksDB 中保存 chunk 元数据、物理位置映射、分组和写入状态。引擎打开时恢复分配及未完成写入信息。内存中维护可快速定位 chunk 的映射，读侧持有引用计数的句柄；物理位置进一步解析到数据文件、块和文件内偏移。[C++ 桥][engine-cpp] · [Rust Engine][engine] · [本地元数据][engine-meta]

**数据布局与回收。** 物理块规格以 64 KiB 到 64 MiB 的二次幂为主，共 11 类。大小选择接近有效数据量，分组分配器复用空闲槽，数据文件通过 `fallocate` 扩配。典型覆盖写利用 COW，新位置承载更新后的字节，旧版本由仍有效的引用保护。append 等路径有优化，具体走向由写请求及版本条件决定。提交使用 RocksDB WriteBatch 推进 chunk 与位置元数据，引用释放后位置可回收。逻辑位置可复用与空间实际归还文件系统是不同的时点。[官方设计笔记][design] · [物理规格][engine-sizes] · [分配器][engine-alloc] · [数据文件与分配][engine-file] · [本地元数据][engine-meta]

**介质路径。** 数据文件实现支持 `O_DIRECT`。C++ 的 `AioReadWorker` 按配置选择 Linux AIO 或 io_uring 读后端。读写对齐、COW 读改写、数据写入与本地元数据提交都是需要分开观察的成本。尤其在所核对提交中，同步副本覆盖按 payload 实际长度处理并对对齐尾部补零。这个边界可作为覆盖缩短、同步重试和读回校验的回归用例。[AioReadWorker][aio] · [数据文件][engine-file] · [基线变更][3fs-version]

## 9. 数据一致性与故障恢复

### 9.1 读写提交

**官方设计与源码。** 写请求带链版本，接收方依据当前路由校验。链头串行化同一 chunk 的写，更新形成 pending 版本并向后传。链尾提交后逐级回传确认，各前驱将本地版本推进到 committed，最终由链头回复客户端。健康副本间可分担读流量，只有 committed 版本时可直接服务。若副本同时持有 pending 与 committed，3FS 的严格读会返回用于重试的状态，客户端可按策略重试。CRAQ 原论文的脏副本路径会向尾节点查询版本。3FS 可由调用方显式选择 relaxed read 来获取未提交数据，前缀缓存示例使用默认读语义。[官方设计笔记][design] · [CRAQ 原论文][craq] · [可靠更新][reliable-update] · [可靠转发][reliable-forward] · [StorageOperator][storage-op]

把 chunk 复制提交、文件长度刷新、应用跨文件发布分别看待。前者控制单 chunk 副本可见性，后两者由文件系统元数据处理和应用协议完成。上层遇到部分写成功、前驱在确认返回前失联等情况，按幂等键或不可变发布约定处理重试。

### 9.2 成员变更、同步与再服务

```mermaid
stateDiagram-v2
    state "离线 offline" as Offline
    state "等待 waiting" as Waiting
    state "同步中 syncing" as Syncing
    state "服务中 serving" as Serving
    state "最后服务副本失联 lastsrv" as Last
    Serving --> Offline: 故障且链还有可用前驱
    Serving --> Last: 触发最后服务副本保护
    Offline --> Waiting: target 重启或替换
    Waiting --> Syncing: 前驱可提供同步
    Syncing --> Serving: 同步完成且心跳报告就绪
    Syncing --> Waiting: 前驱不可用
    Syncing --> Offline: 再次故障
    Last --> Serving: 满足恢复条件
```

该图概括典型 public state 迁移。Mgmtd 依据心跳或租约判断失联，持久路由变更有版本。故障 target 调到链尾，健康节点按新版重试或重定向。返回的 target 先等待前驱，再以 `syncing` 身份接收写入，暂不承担读流量。前驱取得对方的 chunk 元数据，对比 chunk 存在性、链版本和提交/待提交版本，按需传完整 chunk 或清理多余副本。常规写也可在此期间以完整 chunk 更新同步目标。收到 `syncDone` 后，target 在心跳报告就绪，Mgmtd 更新 public state。链尾的 `lastsrv` 是保护态，具体转换见官方状态表。[官方状态表与恢复流程][design] · [TargetMap][target-map] · [同步 RPC][storage-op]

**官方优化与实验关注。** 通过让每块 SSD 上的 target 分布到不同复制链，并分散副本搭配，失去某块盘时，额外读流量由更多幸存盘承担。恢复同时产生读、写和网络负载，实验应同步记录路由收敛耗时、重试率、同步带宽和业务 p99。[官方设计笔记][design] · [放置模型][placement]

## 10. 性能指标与关键优化

| 官方披露 | 环境与口径 |
| --- | --- |
| 约 6.6 TiB/s 聚合读 | 180 台 Storage，每台 2×200 Gbps IB 与 16 块 14 TiB NVMe；约 500 多台客户端，每台 1×200 Gbps IB，测试有训练后台流量。 |
| GraySort 110.5 TiB、30 分 14 秒、约 3.66 TiB/min | 25 台 Storage、50 台 Compute、8,192 个分区，衡量 smallpond 排序整体完成速度。两个阶段都读写 3FS。 |
| KVCache 读峰值约 40 GiB/s | README 图展示配备 1×400 Gbps NIC/节点的 KVCache 客户端读峰值和平均值，另一图是 GC remove IOPS。原文未给 p99 或足够信息来把峰值解释成集群总带宽。 |
| 约 400K 次每秒的 4 KiB 读 | 设计笔记的 FUSE 压测结果，报告内核共享队列锁竞争。以特定软硬件测试现象理解。 |

出处见 [README 性能章节][bench] · [官方设计笔记][design]。

**测量方法。** 用官方 fio USRBIO 外置引擎和 POSIX 路径使用同一组预填充文件，对比 4 KiB 随机读、业务实际 KV 块、1 MiB 以上批量读及混合读写和 GC。记录文件 chunk、条带与副本设置、客户端数、每 Ring 在途深度、NUMA/NIC/SSD 位置、数据热度、请求分布和错误率。优先报告持续吞吐、IOPS、p50/p95/p99/p99.9，并同时采集 `usrbio.piov.*`、Storage 耗时、NIC 流量和设备队列。fio 外置插件来自 `benchmarks/fio_usrbio`，库与插件名称分别见第 3 章和官方构建说明。[fio 引擎][fio] · [Metrics][metrics] · [Ring 指标][ior]

**推演。** 单客户端 400 Gbps 原始线速约 46.6 GiB/s，业务吞吐还受协议和 RDMA/PCIe 路径开销影响。固定 I/O 大小时可用 `带宽 ≈ IOPS × 平均字节数` 交叉核对统计口径。跨节点上限取决于客户端接收能力、存储设备提取能力、网络横截带宽及负载分布。批处理减少 RPC 与唤醒，但凑批时间会直接进入首请求延迟。增大深度前先观察空闲程度、排队时间与 p99，分别在健康、热点、故障和重建场景下定位最先饱和的环节。

## 11. DeepSeek SSD 前缀缓存

### 11.1 公开证据和版本

- **官方披露（2024）。** Fire-Flyer 论文 VI-B 介绍构建于 3FS 上的 3FS-KV，并说明它支撑 DeepSeek 磁盘上下文缓存。同期产品公告描述当时以 64 token 为存储单元。这个数值属于早期 API 口径。[Fire-Flyer AI-HPC 论文][paper] · [2024 上线公告][cache-news]
- **官方披露（V4.1 Flash 生产问答）。** 分页块 KV（主 KV 与 indexer K）由 `kvcache-store` 管理，落在专用 3FS 存储集群，应用层依赖 3FS 冗余。SWA KV 保存在本机主机内存，执行中的块 KV 与 state KV 保存在推理 GPU。问答披露约 100 PiB SSD 容量，agent 与 chatbot 使用约 3 天和 7 天 TTL，回收由该生产部署的 3FS GC 承担。这些数字和策略对应所引生产部署，具体业务层接口、通用 TTL 能力仍需查公开实现。[固定版本生产问答][deepinfer]
- **官方披露（产品接口）。** 当前 API 指南描述必须完全匹配一个已经持久化的前缀单元。单元可由请求边界、检测到的公共前缀或固定间隔产生。调用方从 `usage.prompt_cache_hit_tokens` 和 `usage.prompt_cache_miss_tokens` 观察命中。各时期公告、当前产品契约与底层 SSD 格式应分别追踪。[DeepSeek API 缓存指南][cache-guide]

### 11.2 一次请求如何把前缀命中变成推理加速

![DeepSeek V4.1 Flash 推理系统总览，展示请求入口、Prefill、Decode 与 KV Cache 存储](https://raw.githubusercontent.com/deepseek-ai/DeepInfer/a679bb86ce36e883a98a97733492b686e5b9a08e/doc/images/architecture_overview.png)

*图 11-1　DeepSeek V4.1 Flash 推理系统总览。沿 Entrypoint、Prefill 和 Decode 看请求流，再沿 KV Cache Storage 看跨请求复用的数据流。* [DeepInfer 生产问答][deepinfer-overview]

假设上一轮已持久化一段对话的 KV，新请求在相同 token 前缀后追加了问题。对因果注意力而言，这些前缀位置的 KV 可以在兼容条件下复用。Prefill 仍要计算新后缀，并在注意力中读取历史 KV。省下的是重复前缀的前向计算，后缀的注意力成本仍与可见历史有关。

```mermaid
sequenceDiagram
    participant U as 请求方
    participant E as Entrypoint
    participant K as kvcache-store CHECK
    participant P as Prefill 引擎
    participant F as 异步取块进程
    participant S as 3FS SSD
    participant D as Decode 引擎
    U->>E: 提交含重复前缀的请求
    E->>E: 编码为 token 序列
    E->>K: 检查兼容域与前缀 hash-chain
    K-->>E: 返回候选命中长度
    E->>P: 按 Prefill 配额调度请求
    alt 有可尝试复用的块
        P->>F: 请求加载前缀块
        F->>S: 读取前缀 KV 数据
        S-->>F: KV 数据到主机共享内存
        F-->>P: 取块完成，供引擎按层装入 HBM
        P->>P: 复用已就绪的 KV，计算后缀与必要的重放
    else 未命中
        P->>P: 正常 Prefill，生成本请求的 KV
    end
    P->>D: 交接生成所需的 KV 与运行状态
    D-->>E: 后续 token 流
    E-->>U: 返回生成结果
    D-->>S: 经缓存服务后台写回可复用的新 KV
```

图按逻辑依赖绘制。实际取块、请求排队和逐层计算可以重叠，SWA 查询与恢复也有独立路径。[推理架构与 P/D 分离][deepinfer-overview] · [缓存与数据路径][deepinfer]

1. **匹配与调度。** Entrypoint 用 token 前缀在本地 `kvcache-store` 的 CHECK 角色做 hash-chain 元数据匹配，在路由前得出命中长度。模型权重、部署配置、用户组与 token/块布局等兼容条件限定可复用范围。共享 3FS 让不同 Prefill 实例都能读取同一个已持久化的块前缀，因此公开部署可按上下文长度分桶和剩余计算配额分配请求。计算配额还考虑本步待算 token 与已有前缀长度，已有 KV 的长上下文依然会消耗注意力预算。[Prefill 调度][deepinfer-balancing] · [缓存与兼容性][deepinfer]
2. **从命中到可用。** 查询得到的是匹配结果。独立进程随后从 3FS 异步取分页主 KV 和 indexer K，送到主机共享内存。引擎线程用 GDR 将所需层的数据装入 HBM，尽量和逐层前向重叠。SWA KV 在另一条主机内存路径上，有自己的命中与重放策略。块数据校验和按层就绪共同决定引擎实际能复用多少。公开问答披露了读回校验，但没有给出 3FS 文件打包格式或 V4.1 直接调用的 USRBIO 函数。第 3 章的文件区间加载器可用于理解 I/O 接法。[缓存与数据路径][deepinfer] · [USRBIO API][api-doc]
3. **继续生成与写回。** Prefill 使用已就绪的前缀 KV，完成后缀与必要的重放，再走 P→D 交接让 Decode 继续逐 token 生成。这个交接传的是当前请求的运行状态，存储取块传的是过去请求留下的持久数据。Decode 生成过程中的可复用 KV 可按公开的 write-back 策略进入 3FS，供下一轮命中。该部署把缓存写回失败留在后台处理，在读取时严格校验。[推理架构与 P/D 分离][deepinfer-overview] · [缓存与数据路径][deepinfer]

**示例（按 V4.1 规则简化，非实测）。** 新请求有 8,192 个输入 token，CHECK 找到 6,144 token 的候选块前缀，也就是 48 个 128-token 块。在落盘块有效且对应 SWA 状态可用时，正常需要新算的输入后缀为 2,048 token。如果 SWA 缺失并触发回退一块，按问答给出的命中口径，有效命中降到 6,016 token，待处理范围增到 2,176 token，其中包含 128 token 的重放窗口。若完全未命中，则走整段 Prefill。128 token 是该模型服务的逻辑块粒度，3FS chunk 则按字节配置。[V4.1 命中与重算策略][deepinfer] · [文件布局源码][schema]

### 11.3 3FS 如何影响首 token 延迟

- **让冷前缀有机会被命中。** SSD 的容量和保留时间使冷前缀跨多轮请求保留，且计算节点伸缩后仍能访问。共享存储也让调度器可以把命中的请求交给有空余配额的 Prefill 实例。V4.1 Flash 问答还披露该生产部署用 10+2 纠删码，并在读时并发请求、凑够响应即可解码，以应对慢节点和网络抖动。第 9 章讲的是开源 3FS 基线的 CRAQ 路径。[生产集群与存储][deepinfer-cluster] · [固定版本生产问答][deepinfer]
- **让取回赶在使用之前。** 批量并行读和 RDMA 降低把数据搬到主机的时间，异步取块可和请求准备重叠，分层 H2D 可和前向重叠。真正增加 TTFT 的通常是层需要该 KV 时仍在等待的部分，以及路由前无法隐藏的 CHECK 时间。高命中率会使计算减轻，也可能把瓶颈移到存储 NIC、PCIe 或读队列。[固定版本生产问答][deepinfer] · [DualPath 论文][dualpath]
- **存储读还可以和 P/D 调度一起优化。** DualPath 论文的实验以 3FS 为分布式后端。除了 `3FS → Prefill` 的直读路径，还允许 `3FS → Decode 节点 → Prefill`，由 Decode 节点用空闲的存储 NIC 取块，再通过计算网络 RDMA 转交给 Prefill。这里传输方向为 D→P，目的是给 Prefill 供历史块。完成 Prefill 后的 P→D 交接仍服务于当前请求的生成。这是论文验证的协同设计，具体生产路由策略以各部署资料为准。[DualPath 论文第 4、5、7 节][dualpath]

![DualPath 论文对比两种取块方式，左侧由 Prefill 直接读存储，右侧新增经 Decode 转交的路径](https://arxiv.org/html/2602.21548v2/teaser.png)

*图 11-2　左侧的历史 KV 由 Prefill 直读，右侧还可用 Decode 的存储网卡先取历史块，再转交 Prefill。图中的两条取块路径属于 DualPath 论文设计。* [DualPath 论文图 1](https://arxiv.org/html/2602.21548v2)

**推演与验证。** 在相同输入、请求负载和输出设置下，对照全量 Prefill、显存命中与 3FS 命中。以客户端收到首 token 的 TTFT 和后续 token 间隔（TBT）衡量用户体验，并画出 CHECK、排队、SSD→主机、逐层 H2D、GPU 等待、Prefill 和 P/D 交接的时间线。TTFT 只计入首 token 发出前位于关键路径上的开销，P/D 交接落在首 token 前还是后要按服务实现和 trace 判断。可以用下面的近似式检查收益来源，各项取同一对照下的请求级耗时。

```text
首 token 收益 ≈ 省掉的前缀 Prefill 时间
              − 额外的匹配与调度开销
              − 未被重叠隐藏的取块和 H2D 等待
              − 额外的重放与交接开销
```

记录**候选命中 token、校验后可用 token、按时就绪并实际复用的 token**，按上下文和命中长度分桶比较 TTFT p50/p99、GPU 等待、P/D 交接以及存储 NIC 与 SSD 队列。写回则观察积压、失败率和 SSD 写放大。若预估剩余读等候超过重算成本，可以把回退重算作为实验策略，按请求规模、GPU 负载和带宽验证阈值。

## 12. 对 yuanrong-datasystem 的技术借鉴

对照本机 yuanrong-datasystem 的只读快照 `2ff37e2f7c5fb45f3feea7c3fb969b8f84b920d6`（2026-10-14）。**源码**确认 `KVClient` 提供 `MCreate`、`MSet`、批量 `Get/Read`、`Expire` 等接口，`HeteroClient` 有 `MGetH2D`、`MSetD2H` 和设备内存预注册接口。对比中 3FS 的服务单位是路径、偏移及 Chunk，DataSystem 的接入单位是 key、Buffer 及异构设备数据，项目已有适合承接批量与缓冲复用的接口。[DataSystem 项目][ds] · [本机 KVClient 头文件][ds-kv] · [本机 HeteroClient 头文件][ds-hetero]

| 3FS 经验 | 可验证的 DataSystem 推演 | 最早的验收指标 |
| --- | --- | --- |
| 请求与数据缓冲区分开，显式维护在途额度 | 先为现有批量 Get/Read 和 H2D 引入可观测队列与缓冲区复用，按 Worker 或 NUMA 划分负载。通过小流量实验衡量共享队列是否形成瓶颈，再决定是否引入 Ring。 | 复制字节数、分配与注册耗时、队列 p99、Buffer 生命周期错误 |
| 文件数据路径根据布局直达 target | 对不可变前缀块研究版本化放置描述和路由缓存。变更中的对象及既有 TTL、位置和失效语义继续通过其既有协议处理。 | 健康与扩缩容期的路由刷新率、陈旧位置重试、命中率 |
| 副本搭配降低恢复热点 | 对 Worker/盘/故障域做副本与热度模拟，给重建流量和前台请求设可观察的并发额度。 | 单 Worker 或单盘故障时的 TTFT p99、重建速率、重试与错误率 |
| 共享 SSD 存储与计算独立扩缩容 | 给推理连接器增加可替换的冷层实验：显式兼容域、不可变块、批量读与异步写回。用相同 workload 对照本地/远端 Worker 和 SSD 冷层。 | 有效命中、在期限内就绪的命中、SSD 写放大与每次命中的成本 |

**推演。** 建议先对一个只读加载路径做小规模对照，维持 DataSystem 的对象键、失败码、授权和 TTL 语义。复制协议或放置层需要先明确跨 Worker 的更新语义与故障恢复目标，再决定是否采用链式复制作实验。生产前缀缓存允许缓存 miss 与重算，这个前提与要求持久保存的业务对象需要分别验证。

## 13. 待研究问题

| 问题 | 下一步验证 |
| --- | --- |
| 小 I/O 的真正瓶颈在哪一段？ | 相同文件上做 POSIX 和 USRBIO 的 4 KiB/64 KiB/业务块扫描，逐步增加 Ring、线程、请求窗口与 NUMA 分区，收集 CPU、注册、端到端 p99 和设备队列数据。 |
| 默认严格读在故障窗口会产生怎样的尾延迟？ | 对链头与链中副本分别注入中断，记录链版本更新、pending 重试、读失败率和写回确认。对照 relaxed read，并校验返回版本。 |
| 旧 inode 如何迁到新放置？ | 同时取扩容前后的 inode 布局、链表版本和每 target 占用，试验新增链表、现有链成员迁移、文件重建三种操作的影响。 |
| 引擎对掉电、短写和同步尾部如何处理？ | 对覆盖缩短、末尾对齐、部分写、重启和残留 pending 状态做字节校验，逐项跟读 CXX、Rust 与副本提交路径。 |
| 生产 KV 文件粒度及回收流量如何影响读？ | 保留生产文件布局为未披露项，用自己的单块文件、容器文件和多条带模型分别测放大、回收开销和 TTFT。 |
| DataSystem 引入远端 SSD 冷层的收益边界在哪里？ | 用实际前缀重用分布回放，按命中长度与排队阶段比较直接重算、CPU 内存缓存和共享 SSD；检查 TTL 与冷层写入速率的交互。 |

## 14. 官方资料与源码索引

| 阅读目标 | 入口 |
| --- | --- |
| 版本、使用与部署 | [固定提交][3fs-version] · [项目 README][readme] · [设计笔记][design] · [Setup Guide][setup] · [配置样例][configs] · [放置模型][placement] |
| 应用接口、示例与性能 | [USRBIO 文档][api-doc] · [C ABI][api-h] · [库构建][api-cmake] · [fio USRBIO][fio] · [官方性能数据][bench] · [Metrics][metrics] |
| 客户端 I/O | [UsrbIo.cc][api-impl] · [Shm.cc][shm] · [IovTable.cc][iov] · [IoRing.h][ior-h] · [IoRing.cc][ior] · [FuseOps.cc][fuse-ops] · [FuseClients.cc][fuse-clients] · [PioV.cc][piov] · [StorageClientImpl.cc][storage-client] |
| 元数据与路由 | [Inode][inode] · [DirEntry][dir-entry] · [Open][open] · [Rename][rename] · [FileSession][file-session] · [PruneSession][prune-session] · [事务重试][transaction] · [Layout/File][schema] · [ChainTable][chain-table] · [RoutingInfo][routing] · [Mgmtd 路由][mgmt-route] · [SetChainTableOperation][set-chain] |
| RDMA、复制与恢复 | [IBConnect][ibconnect] · [IBSocket][ibsocket] · [RDMABuf][rdmabuf] · [RDMAControl][rdma-control] · [StorageOperator][storage-op] · [ReliableUpdate][reliable-update] · [ReliableForwarding][reliable-forward] · [TargetMap][target-map] |
| SSD 和本地索引 | [C++ ChunkEngine][engine-cpp] · [Rust Engine][engine] · [MetaStore][engine-meta] · [物理大小][engine-sizes] · [分配器][engine-alloc] · [数据文件][engine-file] · [AioReadWorker][aio] |
| 论文与生产资料 | [Fire-Flyer AI-HPC v1][paper] · [CRAQ 原论文][craq] · [DeepSeek V4.1 Flash 生产问答][deepinfer] · [DualPath 论文][dualpath] · [API 前缀缓存指南][cache-guide] · [2024 磁盘缓存公告][cache-news] |
| DataSystem 对照入口 | [官方项目][ds] · [本机 KVClient 快照][ds-kv] · [本机 HeteroClient 快照][ds-hetero] |

[3fs-version]: https://github.com/deepseek-ai/3FS/commit/e23f2af4a0c39a4270888737a35a7327a5e59a5d
[readme]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/README.md
[design]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/docs/design_notes.md
[setup]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/deploy/README.md
[configs]: https://github.com/deepseek-ai/3FS/tree/e23f2af4a0c39a4270888737a35a7327a5e59a5d/configs
[placement]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/deploy/data_placement/README.md
[api-doc]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/lib/api/UsrbIo.md
[api-h]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/lib/api/hf3fs_usrbio.h
[api-cmake]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/lib/api/CMakeLists.txt
[api-impl]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/lib/api/UsrbIo.cc
[fio]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/benchmarks/fio_usrbio/README.md
[bench]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/README.md#performance
[metrics]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/docs/metrics.md
[shm]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/lib/common/Shm.cc
[iov]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/IovTable.cc
[ior-h]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/IoRing.h
[ior]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/IoRing.cc
[fuse-ops]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/FuseOps.cc
[fuse-clients]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/FuseClients.cc
[piov]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fuse/PioV.cc
[storage-client]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/client/storage/StorageClientImpl.cc
[inode]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/Inode.cc
[dir-entry]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/DirEntry.cc
[open]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/ops/Open.cc
[rename]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/ops/Rename.cc
[file-session]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/FileSession.cc
[prune-session]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/meta/store/ops/PruneSession.cc
[transaction]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/common/kv/TransactionRetry.h
[schema]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fbs/meta/Schema.cc
[chain-table]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fbs/mgmtd/ChainTable.h
[routing]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/fbs/mgmtd/RoutingInfo.cc
[mgmt-route]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/mgmtd/service/RoutingInfo.cc
[set-chain]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/mgmtd/ops/SetChainTableOperation.cc
[ibconnect]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/common/net/ib/IBConnect.cc
[ibsocket]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/common/net/ib/IBSocket.cc
[rdmabuf]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/common/net/ib/RDMABuf.cc
[rdma-control]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/common/net/RDMAControl.cc
[storage-op]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/service/StorageOperator.cc
[reliable-update]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/service/ReliableUpdate.cc
[reliable-forward]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/service/ReliableForwarding.cc
[target-map]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/service/TargetMap.cc
[engine-cpp]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/store/ChunkEngine.cc
[engine]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/chunk_engine/src/core/engine.rs
[engine-meta]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/chunk_engine/src/meta/meta_store.rs
[engine-sizes]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/chunk_engine/src/types/constants.rs
[engine-alloc]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/chunk_engine/src/alloc/group_allocator.rs
[engine-file]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/chunk_engine/src/file/cluster.rs
[aio]: https://github.com/deepseek-ai/3FS/blob/e23f2af4a0c39a4270888737a35a7327a5e59a5d/src/storage/aio/AioReadWorker.cc
[paper]: https://arxiv.org/html/2408.14158v1#S6.SS2
[craq]: https://www.usenix.org/conference/usenix-09/object-storage-craq-high-throughput-chain-replication-read-mostly-workloads
[deepinfer]: https://github.com/deepseek-ai/DeepInfer/blob/a679bb86ce36e883a98a97733492b686e5b9a08e/doc/inference_deployment_qa.md#kv-cache-storage
[deepinfer-overview]: https://github.com/deepseek-ai/DeepInfer/blob/a679bb86ce36e883a98a97733492b686e5b9a08e/doc/inference_deployment_qa.md#inference-system-overview
[deepinfer-balancing]: https://github.com/deepseek-ai/DeepInfer/blob/a679bb86ce36e883a98a97733492b686e5b9a08e/doc/inference_deployment_qa.md#data-parallel-load-balancing
[deepinfer-cluster]: https://github.com/deepseek-ai/DeepInfer/blob/a679bb86ce36e883a98a97733492b686e5b9a08e/doc/inference_deployment_qa.md#cluster--storage
[dualpath]: https://arxiv.org/html/2602.21548
[cache-guide]: https://api-docs.deepseek.com/guides/kv_cache/
[cache-news]: https://api-docs.deepseek.com/news/news0802/
[ds]: https://gitcode.com/openeuler/yuanrong-datasystem
[ds-kv]: https://gitcode.com/openeuler/yuanrong-datasystem/blob/2ff37e2f7c5fb45f3feea7c3fb969b8f84b920d6/include/datasystem/kv_client.h
[ds-hetero]: https://gitcode.com/openeuler/yuanrong-datasystem/blob/2ff37e2f7c5fb45f3feea7c3fb969b8f84b920d6/include/datasystem/hetero_client.h
