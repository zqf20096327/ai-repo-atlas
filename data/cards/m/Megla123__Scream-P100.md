# Megla123/Scream-P100

⭐ 196 · Cuda · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上运行九个大模型的推理引擎集**

Scream P100 在两块 Tesla P100 16 GB 上提供七个推理引擎（六个从零编写），分别适配 Qwen4-35B-A3B、DeepSeek V4/V4.1 Flash、Mistral 5 Nano、Hy4.1 flash 220B 等九个大模型，输出 OpenAI 兼容 API，支持工具调用、长上下文与多路并发会话。README 给出各模型的写入/读取 tok/s 数据表、功耗设置开关、与 llama.cpp 的 KL 数值对照，并提供 build.sh/setup.sh/run.sh 与调参、基准测试脚本。README 另述在 M40、P40、P5000、K6000、Radeon MI25 上的移植。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个引擎中六个从零编写，针对 P100 的 sm_60 架构
- OpenAI 兼容 API，支持工具调用与图片（除两个 DeepSeek 模型）
- q4e 引擎支持最多四路并发会话，长上下文最高 1M tokens
- 提供 tune/check.py、tune/tune.py、bench/bench.py 调参与基准脚本

## 适用场景

- 在家用实验室用退役 Tesla P100 卡本地运行大模型
- 对比不同模型在老显卡上的推理速度与精度
- 在 M40/P40/P5000/K6000 等老卡上跑对应移植版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Scream P100: nine models on seven engines, on two Tesla P100 16 GB. New on GitHub: Tencent's Hy4.1 flash 220B at 47 
> L14: API: OpenAI-compatible
> L23: - 🧠 **Nine big models on two retired Tesla P100 16 GB (2016), on seven engines built for them.**

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 26 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 16 --> 212
    line [32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153, 162, 168, 176, 189, 196, 196]
```

2026-11-30 32 → 2026-12-29 196（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `826bb02af0c5` · [字段定义](../../DATASET.md)*
