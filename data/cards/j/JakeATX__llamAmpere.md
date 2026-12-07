# JakeATX/llamAmpere

⭐ 504 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**针对 RTX 30 系 Ampere 显卡调优的 llama.cpp 推理分支**

llama.cpp 的一个分支，跟踪主线 v1.0，针对 NVIDIA RTX 30 系（8 GB RTX 3070 到 24 GB RTX 3090）加入 GPU 内核优化、按显存大小定制的模型文件和每张卡一个的 `--preset` 预设。机制上使用 Drafter 草稿模型、MTP 多 token 预测与 KV 缓存量化加速解码，支持文本与图像输入，内置 OpenAI 兼容 API 服务器与 Web UI。提供 Linux tar 与 Windows zip 的 Releases 构建，含 CUDA 12.4 运行时；仅支持 RTX 30 系卡与 R550 及以上驱动。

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

- 按显卡显存档位（8/10/12/16/24 GB）提供对应量化模型文件与预设
- 支持 Drafter 草稿模型与内置 MTP 多 token 预测加速
- OpenAI 兼容 API 服务器，支持 image_url 图像输入
- 多用户并发预设（-np 2..4）与跨双卡张量并行

## 适用场景

- 在 RTX 30 系消费级显卡上本地运行大语言模型
- 12 GB 以下小显存卡加载 20 万+ token 长上下文
- 通过 OpenAI 兼容 API 接入本地推理服务
- 单卡为多个用户或 agent 提供并发推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: llamAmpere is llama.cpp (the open-source program that runs AI language models on your own PC) tuned for NVIDIA RTX
> L70: 1. Download the build from Releases: the Linux tar (Ubuntu 22.04 or newer) or the Windows zip. Both need an RTX 30-
> L81: The server listens on http://127.0.0.1:8080 with an OpenAI-compatible API and a web UI. The preset sets context,

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 156 --> 535
    line [187, 296, 311, 352, 376, 378, 380, 382, 385, 393, 399, 402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491, 495, 504]
```

2026-11-07 187 → 2026-12-07 504（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7368bd74281f` · [字段定义](../../DATASET.md)*
