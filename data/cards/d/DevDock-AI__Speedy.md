# DevDock-AI/Speedy

⭐ 157 · C++ · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

Speedy 是 Strata 的一个调优分支，在消费级 NVIDIA 显卡上运行大型开放权重模型，并通过 OpenAI 和 Anthropic 兼容 API 对外提供服务，现有客户端只需改 base URL 即可接入。支持 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Inkling 2 Mini 等模型，上下文最长可至 1M token，附带 MTP 草稿头、工具调用校验与循环打断机制。Windows/Linux 提供预编译引擎，其余显卡从源码编译；AMD HIP 后端处于实验状态。许可证为 Personal & Non-Commercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，客户端改 base URL 即可使用
- 支持 Qwen4-35B-A3B / Qwen3.8-Flash-Next / Inkling 2 Mini，上下文最长 1M token
- 工具调用格式校验与修复、agent 循环打断机制
- 提供按显卡型号的实测配置文件与 AI agent 辅助调优流程

## 适用场景

- 在两张二手游戏显卡上本地运行大模型供编码 agent 调用
- 需要超长上下文（数十万至 1M token）的本地推理场景
- 为 OpenCode、Claude Code、Codex CLI 等客户端提供本地 API 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Speedy is a measured, tuned fork of Strata. It runs large open-weight models
> L17: on consumer NVIDIA cards and serves them over the OpenAI and Anthropic APIs, so the coding agent you already use
> L129: **What you need:** NVIDIA RTX 20-50 cards. Qwen4-35B-A3B: any NVIDIA card(s), one or several, any VRAM (measured

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 44 --> 167
    line [54, 59, 60, 61, 62, 69, 77, 76, 79, 82, 104, 132, 134, 137, 140, 144, 145, 147, 148, 149, 150, 152, 156, 157, 157]
```

2026-11-08 54 → 2026-12-08 157（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `bc55e579a41c` · [字段定义](../../DATASET.md)*
