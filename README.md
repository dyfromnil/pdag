# pdag · DAG 账本与并行共识实验

pdag 是一个用 Go 编写的区块链共识实验项目。它把区块按轮次组织成有向无环图（DAG），让多个区块的投票过程可以重叠进行。主节点根据待打包交易数的变化，调整新区块引用上一轮区块的数量，从而影响每一轮能生成多少个区块。

实验日志可以用来对照分析交易队列长度、目标前驱数、每轮区块数、每秒交易数（TPS）和区块确认延迟。

[快速开始](#快速开始) · [交易流程](#交易流程) · [DAG 如何调整宽度](#dag-如何调整宽度) · [多容器网络实验](#多容器网络实验) · [解读实验数据](#解读实验数据) · [配置与源码](#配置与源码) · [常见问题](#常见问题)

> **适用范围**
>
> 项目使用模拟交易和固定主节点。默认运行 HotStuff 风格的提案与投票流程，另有 PBFT 实验代码。账本校验、共识证书和重启恢复尚不完整，适合在隔离环境中做实验。请勿接入真实资产、业务数据或生产密钥。

## 快速开始

只需 Git、Bash 或 Zsh，以及能运行 Linux 容器的 Docker。下方命令用容器编译三个 Go 程序，再用一个隔离容器启动 **32 个服务端进程和 1 个客户端进程**。所有进程通过回环地址通信，无需开放宿主机端口，也不需要特权容器。

这条路径用于验证从发送交易到收到确认的完整流程。要让节点拥有独立的网络接口并注入延迟，请看[多容器网络实验](#多容器网络实验)。

### 1. 获取代码

```bash
git clone https://github.com/dyfromnil/pdag.git
cd pdag
```

### 2. 编译程序并生成实验密钥

首次运行需要联网拉取镜像和 Go 依赖。仓库已经包含生成好的 [Protobuf 和 gRPC 代码](proto-go/common/block.pb.go)，正常编译无需安装 `protoc`。

在仓库根目录执行以下命令。如果 `experiment/` 已存在，请先停止旧实验并另存该目录。脚本会在 `mkdir experiment` 失败时退出，避免覆盖之前的结果。

```bash
docker run --rm -i --user "$(id -u):$(id -g)" \
  -e HOME=/tmp -e GOPATH=/tmp/go -e CGO_ENABLED=0 \
  -v "$PWD:/src" -w /src golang:1.24-alpine sh -e <<'SH'
mkdir experiment
go build -o experiment/client/main ./cmd/client
go build -o experiment/server0/main ./cmd/server
go build -o experiment/genKeys ./cmd/genKeys
cd experiment
./genKeys
for i in $(seq 0 31); do
  mkdir -p "server$i/store"
  cp -R Keys "server$i/"
done
SH
```

`experiment/server0/main` 是所有节点共用的服务端程序。每个 `serverN/` 目录都有自己的区块目录和一份全体节点的实验密钥。客户端程序位于 `experiment/client/main`。

### 3. 运行一次短实验

下方命令把 `server0` 到 `server31` 和 `client` 都解析到容器内的 `127.0.0.1`。各进程使用不同端口。启动服务端约 3 秒后，客户端连续发送 16 秒模拟交易，随后容器退出，日志和区块文件留在宿主机。

```bash
(
  set -- --add-host client:127.0.0.1
  for i in {0..31}; do
    set -- "$@" --add-host "server$i:127.0.0.1"
  done
  docker run --rm -i --network none "$@" --user "$(id -u):$(id -g)" \
    -v "$PWD/experiment:/lab" -w /lab alpine:3.21 sh -e <<'SH'
for i in $(seq 0 31); do
  (cd "server$i" && exec ../server0/main "N$i") >"server$i/node.log" 2>&1 &
done
sleep 3
grep 'receive pipe started' server0/node.log
cd client
timeout -s INT 16 ./main >client.log 2>&1
SH
)
```

### 4. 检查结果

```bash
cat experiment/client/log/tps.log
tail -n 3 experiment/server0/log/delay.log
tail -n 3 experiment/server0/log/refNum.csv
tail -n 3 experiment/server0/log/roundBlockNum.csv
```

看到 `receive pipe started!` 表示主节点已打开交易入口。正常情况下，`tps.log` 从第二行起会有非零样本，`delay.log` 中的累计区块数会上升，各节点的 `store/` 下会出现 `blockfile_000000` 等文件。

**再次运行前请保存结果。** 程序启动时会清空同名指标日志，存储模块也会从第一个区块文件的零偏移开始写入。推荐每次实验使用全新的 `experiment/` 目录。

## 交易流程

```mermaid
sequenceDiagram
    participant C as 压测客户端
    participant L as 主节点 N0
    participant R as 投票节点（含 N0）
    C->>L: 通过 gRPC 发送 Envelope
    L-->>C: 消息已入队
    L->>L: 批量打包、选择前驱、生成区块
    L->>R: 广播含区块、摘要和签名的提案
    R->>R: 校验区块头摘要和主节点签名
    R-->>L: 对区块摘要签名并投票
    L->>L: 按节点去重，达到阈值后记录确认
    L-->>C: 通过 TCP 返回区块摘要和交易数
```

1. **发交易。** [客户端](client/client.go)持续生成带编号和时间戳的模拟消息，通过双向 gRPC 流发往 `server0:8689`。[服务端](server/server.go)把消息放入队列后立即应答。此时交易还没有得到投票确认。
2. **组块。** [打包器](chain/blockcutter/cutter.go)按消息数和字节数切分批次。主节点读取当前队列长度，选择前驱区块，构造区块头。它可以在前一个区块尚未收齐投票时继续提案，默认最多有 8 个区块等待确认。
3. **提案与投票。** [默认共识实现](consensus/hotstuff-net/consensus.go)把提案发给节点表中的所有节点，包括主节点自身。每个接收方核对区块头摘要和签名，再把签名投票发回主节点。
4. **回报结果。** 主节点按区块摘要和投票节点 ID 去重。源码中的阈值是 `(节点数 / 3) × 2`，先做整数除法，32 个节点时为 20 票。达到阈值后，主节点向 `client:8688` 回报该区块包含的交易数。客户端按区块摘要去重后计算 TPS。

> **如何理解“确认”**
>
> 接收方处理提案时就会调用 `Append`，主节点收到足够投票后也会调用它。因此，磁盘中出现区块不代表它已达到投票阈值。统计确认数量时应读取主节点的 `delay.log`。

## DAG 如何调整宽度

[区块头](blockproto/block.proto)中的 `previous_hash` 是一个列表，每个新区块可以引用上一轮的多个不同区块。图中箭头从新区块指向它引用的前驱，第二轮只画出两个区块。

```mermaid
flowchart RL
    A["第 1 轮 · A"] --> G["第 0 轮 · 创世区块"]
    B["第 1 轮 · B"] --> G
    C["第 1 轮 · C"] --> G
    D["第 2 轮 · D"] --> A
    D --> B
    E["第 2 轮 · E"] --> B
    E --> C
```

[账本实现](chain/blockledger/ledger.go)为每个区块设置可被下一轮引用的次数，默认是 3。每次选中一个前驱，其剩余次数就减 1。上一轮所有可用次数耗尽后，主节点进入下一轮。

以图中的 A、B、C 为例，它们合计可被引用 9 次。如果每个新区块只引用一个前驱，这一轮能生成 9 个区块。如果每个新区块都引用 A、B、C，这一轮只需 3 个区块就会结束。**每轮生成的区块数就是这里说的宽度。** 它和同时等待投票的区块数是两个独立的量。

主节点在每次组块时计算交易池长度的平滑变化量。默认权重来自 `Rate`。

```text
本次变化量 = 0.85 × (当前队列长度 − 上次队列长度) + 0.15 × 上次变化量
```

| 条件 | 默认策略 | 对当前轮组块的影响 |
| --- | --- | --- |
| 平滑变化量大于或等于 0 | 目标前驱数在 1 到 3 之间 | 每个新区块消耗的引用次数较少，当前轮可以更宽 |
| 平滑变化量小于 0 | 目标前驱数在 4 到 6 之间 | 每个新区块尝试引用更多前驱，当前轮趋于收窄 |
| 上一轮已有至少 10 个区块 | 将目标前驱数下限调至 3 | 限制宽度继续增长 |

目标值还取决于上次目标和变化幅度。若上一轮仍可引用的不同区块不足，实际前驱数会小于目标值。例如，创世区块是第 0 轮唯一的区块，第 1 轮的每个区块只能引用它一次。

## 多容器网络实验

要比较网络延迟对共识的影响，可以用 `docker compose` 加载仓库的两份配置，启动 33 个容器。请先完成快速开始的第 1、2 步，跳过第 3 步。如果刚跑过短实验，先保存结果，再用新目录重新准备。

> **请使用独立的 Docker 实验环境。** [服务端配置](docker/docker-compose-servers.yaml)给 32 个容器设置了 `privileged: true`。下面的命令使用固定镜像名 `base:latest`、`server:latest`、`client:latest` 和容器名 `server0` 至 `server31`、`client`。请先确认没有同名资源，并为区块文件和日志预留磁盘空间。

### 构建镜像并启动集群

以下命令在仓库根目录、同一个终端中执行。`pdag_compose` 将两份配置合并到同一个 Compose 项目，使客户端与节点加入同一网络。

```bash
docker build -t base:latest docker/base
docker build -t server:latest -f docker/server/Dockerfile experiment/server0
docker build -t client:latest -f docker/client/Dockerfile experiment/client

export DELAY=40ms JITTER=10ms
pdag_compose() {
  docker compose -p pdag \
    -f docker/docker-compose-servers.yaml \
    -f docker/docker-compose-client.yaml "$@"
}
pdag_compose config --services | wc -l
pdag_compose up -d
pdag_compose ps
```

服务数量应为 33。确认全部服务正在运行后，检查主节点的入口和一个从节点的网络设置。

```bash
pdag_compose logs --tail=20 server0
pdag_compose exec -T server1 tc qdisc show dev eth0
```

`server0` 应打印 `receive pipe started!`，`server1` 应显示 `netem` 及延迟参数。从节点在 `eth0` 的出站方向注入延迟，主节点和客户端没有这条规则。这里设置了 `40ms` 延迟和 `10ms` 抖动，实际区块确认时间还包括通信、签名、排队和写盘等开销。

### 发送交易并停止

[客户端容器](docker/docker-compose-client.yaml)启动后只保持终端可用，需要手动启动压测进程。以下示例运行约 30 秒，并将大量逐笔日志保存在本地。

```bash
pdag_compose exec -T client timeout -s INT 30 ./main >experiment/client/client.log 2>&1
tail -n 5 experiment/client/log/tps.log
tail -n 5 experiment/server0/log/delay.log
pdag_compose down
```

`down` 移除本项目的容器和网络，挂载到 `experiment/` 的文件会保留。如果换了终端，请先重新定义上面的 `pdag_compose` 函数和环境变量。

**做对照实验时**，可分别设置 `DELAY=10ms` 和 `DELAY=40ms`，保持 `JITTER`、节点数、客户端并发数和运行时间相同。每组使用独立的实验目录，重新启动集群并用 `tc qdisc show` 核实参数。

## 解读实验数据

路径均相对于 `experiment/`。两个 `.csv` 文件没有表头，字段之间使用空白字符分隔，可以直接用 `awk` 读取。

| 文件 | 写入时机 | 字段及含义 |
| --- | --- | --- |
| `client/log/tps.log` | 客户端每 5 秒 | 本周期内按区块摘要去重后累计的交易数，除以实际间隔秒数，取整数 |
| `server0/log/delay.log` | 主节点每 5 秒 | `numsOfCommitedBlocks` 为累计确认区块数，`totalDelay` 为累计确认延迟，单位毫秒 |
| `server0/log/refNum.csv` | 每次创建区块 | 第 1 列为初步计算的目标前驱数，第 2 列为主节点当时的待打包交易数 |
| `server0/log/roundBlockNum.csv` | 每轮结束 | 轮次、该轮估算新增交易数、平均每块对应的新增交易数（整数）、该轮区块数 |
| `serverN/store/blockfile_*` | 节点追加区块时 | 节点 N 的二进制区块文件，序号从 `000000` 开始 |

### 计算吞吐量和确认延迟

客户端的初始采样时间戳为 0，首行通常为 0，计算均值时应跳过它。下面第一条命令计算其余各行 TPS 的算术平均值，第二条命令用两次采样间的累计延迟增量除以确认区块数增量，跳过没有新区块的区间。

```bash
awk 'NR > 1 { sum += $1; n++ }
     END { if (n) printf "%.1f TPS\n", sum/n }' experiment/client/log/tps.log

awk 'NR > 1 && $2 > b { printf "%.3f ms/block\n", ($4-t)/($2-b) }
     { b=$2; t=$4 }' experiment/server0/log/delay.log
```

例如，相邻两行的区块数从 100 增至 140，累计延迟从 800 ms 增至 1,160 ms，则这 40 个区块的平均确认延迟是 `(1160 − 800) / (140 − 100) = 9 ms`。计时从主节点创建区块后开始，到投票达标并调用本地追加后结束，不含客户端发送和组块前的等待时间。

### 对照引用数和每轮宽度

- `refNum.csv` 在“上一轮至少有 10 个区块”的修正之前写入。首列也未考虑剩余可用前驱的数量，不能直接当作区块头中实际引用的个数。
- `roundBlockNum.csv` 中的新增交易数按 `轮末队列长度 + 本轮打包交易数 − 轮初队列长度` 估算。第三列的单位是笔/块，第四列才是该轮宽度。
- 例如 `201 902 100 9` 表示第 201 轮生成了 9 个区块，估算新增了 902 笔交易，整数平均值为每块 100 笔。要查看各轮宽度，可以运行 `awk '{ print $1, $4 }' experiment/server0/log/roundBlockNum.csv`。

## 配置与源码

节点表和打包参数集中在 [globleconfig/config.go](globleconfig/config.go)。修改后请重新编译，使用 Compose 时还要重建对应镜像。`DELAY` 和 `JITTER` 单独由 Compose 读取。

如果只想检查源码能否编译，在装有 Go 的机器上进入仓库根目录运行 `go build ./...` 即可。[go.mod](go.mod) 声明的语言版本为 Go 1.15，上面的快速开始使用 Go 1.24 编译 Linux 程序。

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `NodeTable` / `LeaderNodeID` | `N0` 至 `N31` / `N0` | 节点间 gRPC 地址为 `server0:8600` 至 `server31:8631`，主节点固定 |
| `NumOfClient` | 13 | 单个客户端进程分别开启 13 个生成协程和 13 个发送协程 |
| `MaxMessageCount` | 100 | 正常批次达到该消息数时切块 |
| `PreferredMaxBytes` | 3 MiB | 按载荷与签名的字节数计算，单条超大消息单独成块 |
| `NumOfConsensusGoroutine` | 8 | 限制主节点同时等待确认的区块数 |
| `PostReference` / `PreReference` | 3 / 6 | 每个区块可被后继引用的次数 / 新区块目标前驱数上限 |
| `Rate` | 0.85 | 当前队列长度变化在平滑计算中的权重 |
| `DefaultMaxBlockfileSize` | 64 KiB | 区块文件的滚动阈值，与组块大小分开设置 |

### 从哪里读代码

| 想了解的部分 | 入口 |
| --- | --- |
| 交易生成、发送和计数 | [客户端入口](cmd/client/main.go) → [client.go](client/client.go) |
| 节点初始化与消息接收 | [服务端入口](cmd/server/main.go) → [server.go](server/server.go) |
| 消息结构与 RPC | [block.proto](blockproto/block.proto) |
| 批量打包与前驱选择 | [cutter.go](chain/blockcutter/cutter.go) → [ledger.go](chain/blockledger/ledger.go) |
| 共识接口与两条实现路径 | [接口](consensus/consensus.go) · [HotStuff 风格实现](consensus/hotstuff-net/consensus.go) · [PBFT](consensus/pbft/consensus.go) |
| 身份、签名和密钥加载 | [生成密钥](cmd/genKeys/main.go) → [msp.go](msp/msp.go) |
| 区块写盘与文件滚动 | [blockstore.go](chain/blkstorage/blockstore.go) → [blockfile_mgr.go](chain/blkstorage/blockfile_mgr.go) |

### 当前实现的边界

- 服务端直接调用 `hotstuffnet.NewServer`。PBFT 保留在独立包中，没有运行时切换开关。`updateQcHigh` 尚未实现，主节点也不会自动轮换。
- `VerifyCurrentBlock` 当前直接返回 `true`。提案路径会检查区块头摘要和签名，尚未完成区块与本地 DAG 的一致性验证。
- 每个节点都会加载所有节点的公私钥，gRPC 使用明文连接。实验密钥应与其他系统隔离，请勿提交 `experiment/` 目录。
- `constructBlockfilesInfo` 使用初始文件位置，账本启动时重新创建创世区块。请将区块文件视作单次实验的输出。

## 常见问题

**客户端容器在运行，为什么没有 TPS？**

先检查是否执行了 `./main`。客户端容器默认启动 Shell。再检查 `experiment/client/client.log`、主节点的 `receive pipe started!` 和各节点状态，至少等待两个 5 秒采样周期。短实验的各节点日志在 `experiment/serverN/node.log`，Compose 模式使用 `pdag_compose logs --tail=50 server0`。

**为什么最后几笔交易一直没有打包？**

默认打包路径按消息数或字节数切块。配置里虽然有 `BatchTimeOut`，当前提案循环没有按该参数定时切块。低负载下，未满的批次可能一直等待后续消息。

**能只启动 4 个节点吗？**

默认主节点向整个节点表广播，部分 RPC 出错会直接终止进程。要缩小到 4 个节点，保留 `NodeTable` 中的 `N0` 至 `N3`，同步缩小上面脚本的循环范围或 Compose 服务列表，然后重新编译并生成密钥。密钥生成器按节点表长度从 `N0` 连续编号。

**能使用原来的 Makefile 吗？**

可以，使用前请阅读 [Makefile](Makefile) 和 [container.sh](docker/container.sh)。`make build` 会先执行 `sudo rm -rf experiment`，并在宿主机上运行编译出的密钥生成程序。容器目标依赖 `docker-compose` 命令，启停脚本按名称匹配容器，且可能执行全局 `docker container prune`，影响其他项目已停止的容器。上面的快速开始避开了这些清理步骤。
