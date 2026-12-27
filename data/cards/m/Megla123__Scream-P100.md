# Megla123/Scream-P100

⭐ 189 · Cuda · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块旧 Tesla P100 上运行九个大模型的自研推理引擎合集**

为退役 Tesla P100 16 GB（及其他老卡）编写的七个 LLM 推理引擎，其中六个从零实现，分别运行 Qwen4-35B-A3B、DeepSeek V4/V4.1 Flash、Mistral 5 Nano、Muse Glimmer 1.5、Inkling 2 Mini、Hy4.1 flash、Flash-Next/Edge0 等模型，提供 OpenAI 兼容 API、工具调用与图片输入，带 MTP/草稿令牌加速、可选功率开关与 KL 数值校验说明，附 build/setup/run 脚本与调优、基准测试工具。MIT 许可。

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

- 六个从零编写的模型专用引擎（q4e/ds4/m5n/mg/ink2/hy41）
- OpenAI 兼容 API，支持工具调用与图片输入
- 草稿令牌（MTP 层、DFlash 2、prompt lookup）加速与多路并发（q4e 四路）
- 附 tune/check.py、tune/tune.py、bench/bench.py 调优与测速工具

## 适用场景

- 在二手 Tesla P100/P40/M40 等老卡上本地运行大模型
- 自建 OpenAI 兼容的本地推理 API 服务
- 复现或调优老 GPU 上的推理性能参数

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: API: OpenAI-compatible
> L24:  - Six of the engines are written from scratch:

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 204
    line [30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143, 149, 153, 162, 168, 176, 189]
```

2026-11-28 30 → 2026-12-27 189（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8d688e777fc` · [字段定义](../../DATASET.md)*
