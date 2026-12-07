# DevDock-AI/Speedy

⭐ 157 · C++ · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/DevDock-AI/Speedy) · 个人维护

**消费级 GPU 上的本地 LLM 推理引擎，供编码 Agent 调用**

Speedy 是 Strata 的一个经过测量与调优的分支：在消费级 NVIDIA 显卡（RTX 20-50）上运行大型开源权重模型，通过 OpenAI 与 Anthropic 兼容 API 提供服务，客户端只需改 base URL 即可接入。支持的模型包括 Qwen4-35B-A3B、Qwen3.8-Flash-Next（125B）与可选的 Inkling 2 Mini 引擎，上下文最高 1M token。内置 loop breaker、工具调用修复、MTP drafter 等服务端机制；提供 Windows 安装包与 Linux 源码构建路径，README 附多组双 RTX 3080 实测速度表。许可为 Personal & Non-Commercial。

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

- 在消费级 NVIDIA 卡上运行 Qwen4/Qwen3.8-Flash-Next/Inkling 2 Mini，上下文最高 1M token
- 提供 OpenAI 与 Anthropic 兼容 API，编码客户端改 base URL 即接入
- 服务端机制：loop breaker、工具调用修复、微调 MTP draft head
- 按 GPU 型号提供实测预设配置（configs/cards/）与 AI agent 辅助调优提示词

## 适用场景

- 在本地 RTX 显卡上运行大模型供 OpenCode/Claude Code/Codex CLI 等编码 agent 调用
- 长上下文代码任务需要 1M token 窗口的本地推理服务
- 双卡消费级配置下的多 GPU 模型部署与参数调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Speedy is a measured, tuned fork of Strata. It runs large open-weight models
> L17: on consumer NVIDIA cards and serves them over the OpenAI and Anthropic APIs, so the coding agent you already use
> L125: **Then point your client at it.** OpenCode, Claude Code, Codex CLI and other OpenAI- or Anthropic-compatible clien

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11 --> 170
    line [24, 54, 59, 60, 61, 62, 69, 77, 76, 79, 82, 104, 132, 134, 137, 140, 144, 145, 147, 148, 149, 150, 152, 156, 157]
```

2026-11-02 24 → 2026-12-07 157（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `12dc59db9477` · [字段定义](../../DATASET.md)*
