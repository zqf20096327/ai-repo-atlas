# synchopate/llama-modchip

⭐ 1,505 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/synchopate/llama-modchip) · [官网](https://synchopate.github.io/) · 个人维护

**让普通 CPU 无 GPU 运行 30B–763B MoE 大模型的本地推理层**

在 llama.cpp（固定版本 b13449）之上叠加的 CLI 工具层，提供有界 CPU-RAM MoE 缓存、MaxQ 无捐赠量化、RouteCrack 2.0 投机解码与多节点 LAN 内存池化，以 GGUF 权重在 16–64 GB 内存的笔记本/台式机/Mac/小型集群上运行开放权重 MoE 模型。按 RAM 档位提供预设，附带 SHA-256 校验二进制与 JSON 基准日志。明确不面向高并发多用户生产 API，量化相对 BF16 存在可测的困惑度与 KL 散度代价，763B 的 NVMe MoE 缓存需 1–2 轮预热。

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

- CPU-RAM MoE 缓存（--moe-cache-cpu-mib + O_DIRECT）与 0 swap 内存上限
- RouteCrack 2.0 投机解码，官方基准记录 +14–77%
- 多节点 LAN 内存池化（./modchip cluster）
- HARP 提示状态恢复 16.4–38.5 ms，社区排行榜 21 条已验证记录

## 适用场景

- 在没有 GPU 的笔记本或迷你主机上交互式运行大型 MoE 开放权重模型
- 多台 Linux/Mac 机器通过以太网池化内存运行单一大模型
- 用内置 bench/eval 命令跑 CPU 速度与质量门测试并提交分数

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Run frontier-size open models on a normal CPU, in RAM you already own. **llama-modchip** (`v4.2.0`, Apache 2.0) laye
> L90: - **Built for:** Engineers, researchers, and local-AI users running 16 to 64 GB laptops, desktops, Mac Studios, or 
> L44: |`./modchip start` / `stop`|Launches or stops `llama-server` (`:8789`) and fail-closed SSE gateway (`:8787`)|

## 星数曲线

```mermaid
xychart-beta
    title "synchopate/llama-modchip 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1434 --> 1511
    line [1440, 1447, 1455, 1457, 1459, 1464, 1469, 1472, 1475, 1478, 1481, 1484, 1488, 1489, 1492, 1493, 1497, 1498, 1499, 1502, 1503, 1502, 1505]
```

2026-12-01 1,440 → 2026-12-31 1,505（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `472017cc9632` · [字段定义](../../DATASET.md)*
