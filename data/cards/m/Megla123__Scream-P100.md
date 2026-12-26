# Megla123/Scream-P100

⭐ 176 · Cuda · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上运行大型 MoE/稠密模型的自研推理引擎集**

针对两块 Tesla P100 16 GB（Maxwell/Pascal, sm_60）编写的一组 LLM 推理引擎，七个引擎中六个从零实现（q4e、ink2、mg、m5n、ds4、engine-hy4），分别服务于 Qwen4-35B-A3B、Inkling 2 Mini、Muse Glimmer 1.5、Mistral 5 Nano、DeepSeek V4 Flash 等模型；提供 OpenAI 兼容 API（含图片与工具调用）、最多四路并发、最长 1M 上下文，以及 tune/bench 调优与基准脚本。运行需 CUDA 12、双 P100 及 64–128 GB 系统内存，通过 build.sh/setup.sh/run.sh 构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个自研引擎分别针对特定模型与 P100 硬件实现
- OpenAI 兼容 API，支持图片、工具调用与最多四路并发
- 精确性开关：默认路径与构建前版本 KL 0 校验
- tune/check.py、tune/tune.py、bench/bench.py 等调优与基准工具

## 适用场景

- 在老旧 Tesla 数据中心卡上本地运行百亿至千亿参数 MoE 模型
- 本地搭建 OpenAI 兼容 API 同时服务多个会话
- 针对自己的 GPU/RAM 配置测量并调优推理开关

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Big MoE and dense models on two retired Tesla P100s. Loud fans, fast tokens.**
> L12: API: OpenAI-compatible
> L44:  - an OpenAI-compatible API, pictures and tool calls;

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 191
    line [25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153, 162, 168, 176]
```

2026-11-27 25 → 2026-12-26 176（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4f20d4f1ea7f` · [字段定义](../../DATASET.md)*
