# kekzl/imp

⭐ 80 · C++ · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kekzl/imp) · 个人维护

**在 RTX 50/PRO Blackwell 单卡上本地运行大模型的推理服务器**

面向 NVIDIA Blackwell（GeForce RTX 50 与 RTX PRO）单卡的本地大模型推理引擎，以 Docker 容器形式交付，暴露 OpenAI 与 Anthropic 兼容 API、内置网页聊天界面，支持工具调用、JSON 输出、流式与多模态。仅支持 NVFP4/FP8 格式的 SafeTensors 模型；可将超出显存的 MoE 专家放至主机内存运行。README 声明仅支持该一代显卡、无多 GPU/CPU/AMD 路径，由单人维护。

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

- 一个 docker run 启动，提供 OpenAI/Anthropic 兼容 API 与内置网页聊天
- 支持把超出显存的模型（123.6 GiB）以专家驻留主机内存方式在 32 GB 卡上运行
- 支持工具调用、JSON 输出、思考模型与流式输出
- 附带与 vLLM 0.31.0 的公开基准数据与原始日志

## 适用场景

- 在自己的 RTX 50/RTX PRO 卡上本地运行 Qwen 系列模型，数据不出机器
- 让 Claude Code、Codex 等 OpenAI 兼容客户端接入本地模型
- 在 32 GB 显存卡上运行远大于显存的大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **imp runs AI chat models on your own NVIDIA graphics card** (any GeForce RTX 50 or RTX PRO Blackwell). Chat apps a
> L27: **You need:** an RTX 50 or RTX PRO Blackwell card, Linux or Windows with WSL2, Docker with the NVIDIA Container Too
> L66: - **Your apps and coding agents** (Claude Code, Codex, any OpenAI app): set the base URL to **`http://localhost:808

## 星数曲线

```mermaid
xychart-beta
    title "kekzl/imp 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-11-29"]
    y-axis "stars" 40 --> 131
    line [47, 79, 124, 47, 71, 83, 79, 80, 80]
```

2026-10-27 47 → 2026-11-29 80（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `56a61080343a` · [字段定义](../../DATASET.md)*
