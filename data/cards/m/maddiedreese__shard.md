# maddiedreese/shard

⭐ 58 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/maddiedreese/shard) · 个人维护

**跨多台 Mac/Windows 组网聚合算力，本地跑更大 GGUF 模型**

一个 Python 编排脚本，将多台 Mac 与 Windows PC 通过千兆以太网组成 llama.cpp RPC 集群：选一台机器作协调器，其余作 worker，shard 负责启动各节点的 ggml-rpc-server 并把地址传给 llama-cli，由 llama.cpp RPC 做层级模型切分与推理。支持通过 -hf 拉取或 -m 指定 GGUF 模型、--list-devices 检查设备、可选 CPU 后端与端口。要求所有节点使用同一构建的 RPC 版 llama.cpp，RPC 无鉴权，须使用私有网络；worker 数量无上限，受网络、内存与上下文长度限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 macOS 与 Windows 混合组网，任一系统可担任协调器或 worker
- 通过 llama.cpp RPC 按层切分模型，worker 在加载时接收分配的张量
- 支持 -hf 在线拉取 GGUF 与 -m 本地模型，--list-devices 排查部署
- 提供 Mac-to-Windows 的 bash 一键部署脚本与 USB 安装包生成

## 适用场景

- 用手头多台笔记本聚合内存跑单机装不下的 GGUF 模型
- 家庭实验室里以千兆以太网搭建本地分布式推理环境
- 在无鉴权的隔离内网中实验 llama.cpp RPC 层级并行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run a local language model across a mix of Macs and Windows PCs. Pick one machine to coordinate inference and use th
> L32: Extract matching RPC-enabled llama.cpp builds for each operating system and CPU architecture. I used Unsloth build 
> L41: python3 shard.py --bin-dir ./runtime worker --bind 10.42.8.11

## 星数曲线

```mermaid
xychart-beta
    title "maddiedreese/shard 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 63
    line [7, 53, 54, 55, 56, 57, 58, 58]
```

2026-12-03 7 → 2027-01-01 58（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8dca67387877` · [字段定义](../../DATASET.md)*
