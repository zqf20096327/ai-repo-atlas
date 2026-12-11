# DevDock-AI/Speedy

⭐ 162 · C++ · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/DevDock-AI/Speedy) · 组织维护

**消费级 GPU 上的本地 LLM 推理引擎，供编码 agent 调用**

Strata 的调优分支：在消费级 NVIDIA 显卡上运行大型开源权重模型，通过 OpenAI 与 Anthropic 兼容 API 对外服务，客户端仅需更改 base URL。支持 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Inkling 2 Mini 等模型，带 MTP drafter 加速、最长 1M 上下文、工具调用修复与循环中断机制。setup.sh 自动下载模型与 drafter 并生成硬件配置；RTX 20/30/40/50 卡提供预编译引擎，其他卡需源码编译。许可证为 Personal & Non-Commercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 API，客户端改 base URL 即可接入
- Qwen4-35B-A3B 支持最长 1M 上下文、图片输入与 effort 级别
- 自带调优 drafter 与工具调用修复、循环中断等 agent 稳定性机制
- 按 GPU 型号提供实测配置，支持 AI agent 辅助自动调参

## 适用场景

- 在两张消费级游戏显卡上本地运行大模型供编码 agent 使用
- 让 Claude Code/OpenCode/Codex CLI 指向本地推理服务
- 长文档（数十万 token）场景下的本地推理与召回验证
- 用 AI agent 自动为自有显卡调优上下文与显存配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: Speedy is a measured, tuned fork of Strata. It runs large open-weight models
> L17: on consumer NVIDIA cards and serves them over the OpenAI and Anthropic APIs, so the coding agent you already use
> L139: **What you need:** NVIDIA RTX 20-50 cards. Qwen4-35B-A3B: any NVIDIA card(s), one or several, any VRAM (measured

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/Speedy 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 51 --> 172
    line [61, 62, 69, 77, 76, 79, 82, 104, 132, 134, 137, 140, 144, 145, 147, 148, 149, 150, 152, 156, 157, 159, 162, 162]
```

2026-11-12 61 → 2026-12-11 162（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `79faf33ab876` · [字段定义](../../DATASET.md)*
