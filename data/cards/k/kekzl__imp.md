# kekzl/imp

⭐ 80 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kekzl/imp) · 个人维护

**本地运行 AI 聊天模型的推理引擎，面向 Blackwell 显卡**

在 NVIDIA Blackwell（RTX 50 / RTX PRO）单卡上本地运行 AI 聊天模型的推理服务器，以 Docker 容器分发，提供 OpenAI 与 Anthropic 兼容 API 及内置聊天界面，数据不出本机。仅支持 NVFP4/FP8 SafeTensors 模型，可将专家权重放入主机内存以运行超出显存的模型。不支持多 GPU、CPU 与 AMD；开发者为个人，仅在一块 RTX 5090 上测试。代码由 Claude Code 生成并保留审计记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容 API（base URL 设为 /v1），兼容 Claude Code、Codex 等 OpenAI 应用
- 专家权重驻留主机内存，可在 32 GB 显卡上运行 123.6 GiB 的模型
- 单 Docker 容器启动，无需安装 CUDA toolkit 或 Python
- 内置聊天界面，支持工具调用、JSON 输出、流式输出

## 适用场景

- 在个人 RTX 50 显卡上私有运行聊天模型
- 让本地编码 agent 通过 OpenAI 兼容 API 接入自托管模型
- 在 32 GB 显卡上运行超出显存容量的大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **imp runs AI chat models on your own NVIDIA graphics card** (any GeForce RTX 50 or RTX PRO Blackwell). Chat apps a
> L69: - **Your apps and coding agents** (Claude Code, Codex, any OpenAI app): set the base URL to **`http://localhost:808

## 星数曲线

```mermaid
xychart-beta
    title "kekzl/imp 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2027-01-01"]
    y-axis "stars" 79 --> 82
    line [80, 81, 80, 80]
```

2026-12-02 80 → 2027-01-01 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `28b45c18efe8` · [字段定义](../../DATASET.md)*
