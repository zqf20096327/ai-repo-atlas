# mw00/MayaEngine

⭐ 4,635 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mw00/MayaEngine) · [官网](https://mayaengine.dev) · 个人维护

**在自有 NVIDIA/AMD/Intel GPU 上本地运行大模型的推理引擎**

本地 LLM 推理引擎，内置六个模型家族的量化版本（GLM、DeepSeek、Hy4、Mistral、Qwen、Inkling），通过把活跃专家放在 GPU、其余放在 RAM 与 NVMe SSD 并随对话迁移的方式运行超大 MoE 模型。提供 OpenAI 与 Anthropic 兼容 API、浏览器聊天界面、模型下载/加载/删除管理页，支持最多 8 路并发请求。引擎 maya-core 以 Apache-2.0 许可，应用层以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分级驻留 GPU/RAM/SSD 并随对话动态迁移
- OpenAI 与 Anthropic 兼容 API，支持工具调用
- 浏览器内置聊天、实时监控与模型管理页
- 支持最多 8 个并发请求

## 适用场景

- 在自有 GPU 工作站上本地运行超大 MoE 模型
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API
- 一台 PC 上多人或多会话同时使用模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L28: **GLM-5.3-Flash**, **DeepSeek-V4.1-Flash-1214** and **-1017**, **Hy4.1-Flash / Hy4-Flash**, **Mistral 5 Nano (`Nemo
> L37: - **Plugs into your tools:** OpenAI- and Anthropic-compatible API with tool calls, ready for coding agents.
> L55: **Standalone per-user installer (`v2.0.0`, recommended):** download `maya-engine-2.0.0-linux-x86_64.sh` (Linux) or

## 星数曲线

```mermaid
xychart-beta
    title "mw00/MayaEngine 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4621 --> 4623
    line [4622, 4622]
```

2027-01-01 4,622 → 2027-01-02 4,622（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ecc1cf1006f0` · [字段定义](../../DATASET.md)*
