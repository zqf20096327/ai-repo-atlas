# kekzl/imp

⭐ 80 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kekzl/imp) · 个人维护

**在 NVIDIA Blackwell 显卡上私有运行大语言模型的推理引擎**

一个仅面向 NVIDIA GeForce RTX 50 与 RTX PRO Blackwell 系列显卡的本地聊天模型推理引擎：以单个 Docker 容器交付，提供 OpenAI 与 Anthropic 兼容 API 及内置网页聊天，数据不出本机。支持 NVFP4/FP8 格式的 SafeTensors 模型，可将 MoE 专家权重放入主机内存以运行超出显存容量的模型。仅支持单卡、不支持多 GPU/CPU/AMD；维护者声明仅在一块 RTX 5090 上测试，所有代码由 AI coding agent 编写并保留审计记录。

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

- OpenAI 与 Anthropic 兼容 API，指向 http://localhost:8080/v1 即可接入应用与 coding agent
- MoE 专家权重驻留主机内存，可运行超出显存的模型（123.6 GiB 模型跑在 32 GB 卡上）
- 单 docker run 启动，无需 CUDA toolkit 与 Python
- 提供内置聊天网页界面与推理速度显示

## 适用场景

- 在自己的 RTX 50/RTX PRO 显卡上离线私有运行聊天模型
- 为 Claude Code、Codex 等本地 coding agent 提供兼容 API 后端
- 在浏览器中与本地部署的模型对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **imp runs AI chat models on your own NVIDIA graphics card** (any GeForce RTX 50 or RTX PRO Blackwell). Chat apps a
> L29: **You need:** an RTX 50 or RTX PRO Blackwell card, Linux or Windows with WSL2, Docker with the NVIDIA Container Too

## 星数曲线

```mermaid
xychart-beta
    title "kekzl/imp 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-24"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 80, 80]
```

2026-11-25 79 → 2026-12-24 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `be53e4bde626` · [字段定义](../../DATASET.md)*
