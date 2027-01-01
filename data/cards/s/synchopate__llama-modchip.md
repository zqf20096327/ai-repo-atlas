# synchopate/llama-modchip

⭐ 1,505 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 组织维护

**让普通CPU零GPU运行超大MoE开源模型的llama.cpp推理层**

在 llama.cpp（固定版本 b13449）之上封装的本地推理工具：叠加有界 CPU-RAM MoE 缓存、MaxQ 量化、RouteCrack 2.0 投机解码与多节点局域网内存池化，通过统一 CLI 提供 setup/chat/bench/cluster 等子命令。面向拥有 16–64 GB 内存笔记本、台式机、Mac Studio 或小型局域网集群的工程师、研究者与本地 AI 用户，以单用户交互方式运行 30B–763B 开源权重 MoE 模型。README 明确不适用于高并发多用户生产 API 场景，且低比特量化会带来可测的困惑度/KL 散度代价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 llama.cpp 之上叠加 CPU-RAM MoE 缓存、MaxQ 量化与 RouteCrack 2.0 投机解码
- 多节点局域网 RAM 池化（./modchip cluster）
- 按内存分档的模型预设（8–24 GB 至 64 GB）与基准/评测子命令
- 提供 SHA-256 校验的便携二进制与 JSON 基准证明日志

## 适用场景

- 在没有 GPU 的笔记本或迷你主机上本地运行大参数 MoE 模型
- 用局域网内多台机器的内存合池运行超大模型
- 对自己的 CPU 硬件跑分并提交社区排行榜

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Run frontier-size open models on a normal CPU, in RAM you already own. **llama-modchip** (`v4.2.0`, Apache 2.0) laye
> L105: - **Built for:** Engineers, researchers, and local-AI users running 16 to 64 GB laptops, desktops, Mac Studios, or
> L44: |`./modchip start` / `stop`|Launches or stops `llama-server` (`:8789`) and fail-closed SSE gateway (`:8787`)|

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1442 --> 1510
    line [1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492, 1493, 1497, 1498, 1499, 1502, 1503, 1502, 1505, 1505]
```

2026-12-02 1,447 → 2027-01-01 1,505（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a0ed229df2f3` · [字段定义](../../DATASET.md)*
