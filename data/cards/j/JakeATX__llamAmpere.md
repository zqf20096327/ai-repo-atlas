# JakeATX/llamAmpere

⭐ 491 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**针对 RTX 30 系 Ampere 显卡调优的 llama.cpp 分支，面向本地 LLM 推理用户**

基于 llama.cpp 的 fork，针对 NVIDIA RTX 30 系（3070–3090）显卡调整 GPU 代码，提供按显存容量定制的 GGUF 模型文件与每张卡一个的 --preset 配置。内置 Drafter 草稿模型、MTP 多 token 预测、KV cache 量化与 LSA 等机制，使 12 GB 显卡可运行 200K+ 上下文。附 OpenAI 兼容 API 服务器与 Web UI，支持图像输入与多请求并发。提供 Linux/Windows 预编译包，需 RTX 30 系卡与 R550+ 驱动，无需 CUDA toolkit；源码构建与 Docker 方式见文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每张卡一个 --preset，自动设置上下文、显存与采样参数
- Drafter 草稿模型与 MTP 多 token 预测加速解码
- KV cache 量化与 LSA 使小显存卡支持 262K 上下文
- OpenAI 兼容 API 服务器与 Web UI，支持图像输入

## 适用场景

- 在 RTX 3090/3080/3070 上本地运行长上下文 LLM
- 12 GB 显存配置运行 200K+ token 上下文
- 本地搭建 OpenAI 兼容 API 服务供 agent 多请求调用
- 为本地模型加载自定义 GGUF 文件并按显卡选型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: llamAmpere is llama.cpp (the open-source program that runs AI language models on your own PC) tuned for NVIDIA RTX
> L4: 30-series "Ampere" cards, from the 8 GB RTX 3070 to the 24 GB RTX 3090. It tracks mainline llama.cpp v1.0 and adds
> L71: 1. Download the build from Releases: the Linux tar (Ubuntu 22.04 or newer) or the Windows zip. Both need an RTX 30-

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 157 --> 521
    line [207, 187, 296, 311, 352, 376, 378, 380, 382, 385, 393, 399, 402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 473, 481, 484, 491]
```

2026-11-02 207 → 2026-12-05 491（+284）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4fae1af76090` · [字段定义](../../DATASET.md)*
