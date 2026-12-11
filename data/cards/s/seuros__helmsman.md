# seuros/helmsman

⭐ 32 · Rust · 推送 2026-12-04 · [GitHub](https://github.com/seuros/helmsman) · 个人维护

**给 AI 编码 agent 动态提供上下文感知指令的 MCP 服务器**

面向 AI 编码 agent 的指令服务：通过 MCP 服务器模式与 CLI 输出经 Jinja2 模板渲染的动态指令，按模型能力分 monkey/engineer/agi 三档调整详略，并检测 OS、shell 与可用工具适配环境。模型→档位映射预置 Anthropic、OpenAI、Google 等主流模型，未知模型默认 engineer。项目技能存于 .skills/ 自动发现；另含 goal gate 生命周期管理。无状态、不做持久化与提示工程优化。以 Rust 编写，cargo 安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 MCP 与 CLI 输出按模型档位与环境自适应的 Jinja2 模板指令
- monkey/engineer/agi 三档能力分层，预置主流模型映射
- 自动检测 OS、shell 与可用工具（标注为尽力而为）
- goal gate（FreeChaOS）工作流：work → check_goal → Jev verdict

## 适用场景

- 为不同能力的编码 agent 提供相应详略程度的项目指令
- 在不同 OS/shell 环境下避免静态 AGENTS.md 中的环境错误指引
- 为 agent 工作流接入目标检查的门控机制

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Adaptive instruction server for AI coding agents.
> L20: Helmsman serves **dynamic, context-aware instructions** via MCP (and CLI):
> L156: Helmsman is infrastructure, not a product.

## 星数曲线

```mermaid
xychart-beta
    title "seuros/helmsman 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-29", "2026-12-11"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-12 31 → 2026-12-11 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dba13a9368f9` · [字段定义](../../DATASET.md)*
