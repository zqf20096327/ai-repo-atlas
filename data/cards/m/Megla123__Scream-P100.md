# Megla123/Scream-P100

⭐ 162 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两张旧 Tesla P100 上运行大模型的推理引擎集合**

Scream P100 是一组为 Tesla P100 16 GB 编写的 LLM 推理引擎集合：六个引擎中五个从零编写（q4e、ink2、mg、m5n、engine-hy4），另一个是 Strata 分层引擎的 P100 移植版，用于运行 Qwen4-35B-A3B、Inkling 2 Mini、Muse Glimmer 1.5、Mistral 5 Nano 等 MoE 与稠密模型，并提供 OpenAI 兼容 API、多路并发会话、最长 1M 上下文。面向用旧数据中心 GPU 做本地推理的用户，依赖 CUDA 12，提供 build.sh/setup.sh/run.sh 一键脚本与调优/基准工具。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个引擎，其中五个为 P100 从零编写，strata-split-2 为 Strata 引擎移植
- 提供 OpenAI 兼容 API，支持图片输入、工具调用与最多四路并发会话
- 可选功率开关（Q4E_READ_POWER 等），默认不更改显卡功率限制
- 附 tune/check.py、tune/tune.py、bench/bench.py 调优与基准测试工具

## 适用场景

- 用两张旧 Tesla P100 本地运行 30B-145B 级别的 MoE 与稠密模型
- 通过 OpenAI 兼容 API 在本机同时服务多个聊天会话
- 在其他 Maxwell/Pascal/Kepler 老卡（M40/P40/P5000/K6000）上寻找可用推理构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Big MoE and dense models on two retired Tesla P100s. Loud fans, fast tokens.**
> L20:  - Five of the six engines are written from scratch:
> L40:  - an OpenAI-compatible API, pictures and tool calls;

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 176
    line [17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153, 162]
```

2026-11-25 17 → 2026-12-24 162（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0cbe5d5a0651` · [字段定义](../../DATASET.md)*
