# kekzl/imp

⭐ 80 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kekzl/imp) · 个人维护

**在 NVIDIA Blackwell 显卡上本地私有运行 AI 聊天模型**

imp 是一个 LLM 推理服务器：在单张 NVIDIA GeForce RTX 50 或 RTX PRO Blackwell 显卡上本地运行聊天模型，提供 OpenAI 与 Anthropic 兼容 API 和内置网页聊天，数据不离开本机。通过一个 docker run 容器启动，无需 CUDA toolkit 或 Python；模型需为 SafeTensors 格式（NVFP4 或 FP8）。仅支持 Blackwell 一代显卡，不支持多 GPU、CPU、AMD；由单个维护者开发，在一台 RTX 5090 上测试。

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

- 提供 OpenAI 与 Anthropic 兼容 API，ChatGPT/Claude 类应用可直接接入
- 单容器 docker run 部署，无需 CUDA toolkit 与 Python
- 支持大于显存的模型：专家权重驻留主机内存（如 123.6 GiB 模型在 32 GB 卡上运行）
- 支持工具调用、JSON 输出、思维模型、流式输出与图像输入

## 适用场景

- 在没有云端的本机运行大模型聊天
- 让 Claude Code、Codex 等编程 agent 指向本地 API 使用
- 单张 RTX 50/RTX PRO 显卡上为多个用户同时提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **imp runs AI chat models on your own NVIDIA graphics card** (any GeForce RTX 50 or RTX PRO Blackwell). Chat apps a
> L29: **You need:** an RTX 50 or RTX PRO Blackwell card, Linux or Windows with WSL2, Docker with the NVIDIA Container Too

## 星数曲线

```mermaid
xychart-beta
    title "kekzl/imp 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 44 --> 86
    line [47, 71, 83, 79, 80, 81, 80, 80]
```

2026-11-07 47 → 2026-12-07 80（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d72842e948eb` · [字段定义](../../DATASET.md)*
