# JakeATX/llamAmpere

⭐ 588 · C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系显卡调优的 llama.cpp 分支推理运行时**

llama.cpp 的分支，跟踪主线 v1.0，针对 NVIDIA RTX 30 系列（8 GB 3070 至 24 GB 3090）做 GPU 代码调优：按显卡提供预设与对应 GGUF 模型文件，使用 drafter/MTP 投机解码与 KV 缓存量化，README 给出各卡在 100K 提示词下的解码速度与内存占用表。以 Linux tar 与 Windows zip 预编译包发布，需 RTX 30 系卡与 R550+ 驱动；自带 OpenAI 兼容服务器与网页界面，支持图像输入与多用户并发（24 GB 卡）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 RTX 30 系显存档位一个 --preset 预设与配套 GGUF 模型文件
- Drafter/MTP 投机解码与 4-bit KV 缓存量化
- OpenAI 兼容 API 服务器与网页界面，支持 image_url 图像输入
- 支持小显存（8-12 GB）长上下文与多用户并发（-np）

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行大语言模型
- 单卡跑 20 万 token 级长上下文对话
- 为 coding agent 提供本地 OpenAI 兼容推理端点

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: llamAmpere is llama.cpp (the open-source program that runs AI language models on your own PC) tuned for NVIDIA RTX
> L81: The server listens on http://127.0.0.1:8080 with an OpenAI-compatible API and a web UI. The preset sets context,
> L70: 1. Download the build from Releases: the Linux tar (Ubuntu 22.04 or newer) or the Windows zip. Both need an RTX 30-

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 365 --> 605
    line [385, 393, 399, 402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504, 516, 533, 549, 560, 568, 571, 585]
```

2026-11-17 385 → 2026-12-16 585（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `90f3cf7b9495` · [字段定义](../../DATASET.md)*
