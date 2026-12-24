# Megla123/Scream-P100

⭐ 162 · Cuda · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块旧 Tesla P100 上本地运行大型 MoE/稠密模型的推理引擎集合**

针对两块 Tesla P100 16 GB GPU 的本地 LLM 推理项目，包含七个推理引擎（六个自研，如 q4e、ink2、mg、m5n、ds4），分别运行 Qwen4-35B-A3B、Inkling 2 Mini、Muse Glimmer 1.5、Mistral 5 Nano、DeepSeek V4 Flash 等模型。提供 OpenAI 兼容 API、图片与工具调用支持、最高约 78 万-100 万 token 上下文、最多四路并发对话，附 build.sh/setup.sh/run.sh 一键部署脚本及调优/基准测试工具。README 中的速度数据均标注 KL 散度对照值（多与 llama.cpp 对照）。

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

- 七个推理引擎，其中六个从零编写，面向 P100 (sm_60) 等 Maxwell/Pascal 架构卡
- OpenAI 兼容 API，支持图片、工具调用与最多四路并发对话
- 提供 tune/check.py、tune/tune.py、bench/bench.py 调优与基准测试工具
- 默认无损优化，所有有损开关默认关闭，功耗提升为显式 opt-in

## 适用场景

- 在退役的 Tesla P100/M40/P40 等老卡上本地运行大参数 MoE 模型
- 通过 OpenAI 兼容 API 在本地部署多路并发对话服务
- 针对自己的 GPU 配置测量并调优推理开关参数

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Big MoE and dense models on two retired Tesla P100s. Loud fans, fast tokens.**
> L12: API: OpenAI-compatible
> L44:  - an OpenAI-compatible API, pictures and tool calls;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `69e99245b431` · [字段定义](../../DATASET.md)*
