# simplexai-labs/PolyStrata

⭐ 3,341 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护

**在个人电脑上运行大模型的本地推理引擎与 API 服务器**

面向普通 PC 用户的本地大模型运行方案：通过 Strata 引擎与自研 strata-poly 引擎运行多款 MoE 与稠密模型（GGUF、NVFP4 等量化格式），提供 OpenAI/Anthropic 兼容的本地 API、CLI 与模型热切换；支持 Windows/Linux/macOS 一键安装与 Docker 部署，README 给出各硬件档位的吞吐测试数据。数据不出本机。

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

- 双引擎架构：Strata 引擎运行 Qwen3.8-Flash-Next，strata-poly 运行 GLM 5.3 Flash 等十余款模型
- 本地提供 OpenAI/Anthropic 兼容 API，支持一键启动 Claude Code/Codex/OpenCode 编码代理
- Windows/Linux/macOS 一键安装脚本与 GHCR Docker 镜像（CUDA 12/13、ROCm）
- README 按显卡/内存档位给出各模型 tokens/s 实测数据

## 适用场景

- 在本地 PC 上跑大模型对话与写代码，数据不出机
- 给本地编码代理（Claude Code 等）接自托管模型后端
- 按手头显卡与内存选型并预估推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: |**PolyStrata**|Local MoE & dense model engine, API server, and CLI|Latest Releases (macOS / Linux / Windows)|
> L68: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1628 --> 3496
    line [1783, 1853, 1894, 1977, 2065, 2134, 2262, 2405, 2455, 2520, 2583, 2635, 2706, 2743, 2808, 2874, 2924, 2977, 3024, 3060, 3088, 3129, 3159, 3202, 3237, 3306, 3341]
```

2026-12-02 1,783 → 2026-12-31 3,341（+1,558）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fe9f03cca231` · [字段定义](../../DATASET.md)*
