# duort-project/duort

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/duort-project/duort) · [官网](https://doi.org/10.5281/zenodo.24944506) · 组织维护

**为机器人 System 1+System 2 策略提供低延迟推理服务的引擎**

面向双系统机器人策略的推理服务引擎，开箱运行 pi05、GR00T、SmolVLA 等模型，通过跨 Slow/Fast 流的锁自由分页 KV 与潜变量缓存、Split-K 交叉注意力、C++ deadline batching、CUDA Graph 切片与 FP8 量化降低延迟、提升多机器人并发。提供 OpenPI 兼容的 WebSocket 服务端与 GPU 基准 CLI，支持 Hugging Face/OpenPI 检查点加载、自定义策略接入及多 GPU/边云部署。仅支持 Linux（Python 3.10–3.12，NVIDIA SM80+），Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开箱支持 pi05、GR00T、SmolVLA 双系统策略模型
- 提供 OpenPI 兼容的 duort serve 服务端与 duort bench 基准 CLI
- 支持单 GPU、多 GPU 分解部署与边云拆分服务
- 自定义策略可通过 SlowBackbone/FastHead 接口接入

## 适用场景

- 用单张 GPU 同时为多台机器人提供低延迟策略推理
- 为自研的 System 1+System 2 模型搭建服务端
- 对机器人策略做 GPU 性能基准测试
- 在边云之间拆分部署 Slow/Fast 模型阶段

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **DuoRT** is a fast serving engine for dual-system robot policies—running today's mainstream System 1 + System 2 mo
> L44: - Drop-in OpenPI-compatible WebSocket server (`duort serve`) and GPU benchmark CLI (`duort bench`)

## 星数曲线

```mermaid
xychart-beta
    title "duort-project/duort 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 11 --> 32
    line [12, 19, 28, 31, 31]
```

2026-12-03 12 → 2026-12-08 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d78c5deecc6e` · [字段定义](../../DATASET.md)*
