# jonathanmr22/pact

⭐ 16 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/jonathanmr22/pact) · 个人维护

**给 AI 编码代理提供治理基础设施的 Claude Code 插件框架**

PACT 是面向 AI 编码代理（Claude Code、Cursor、Copilot Workspace 等）的模块化治理框架，以 Claude Code 插件市场形式分发。核心机制分三层：shell hook 机械拦截可 grep 检测的违规（硬编码密钥、危险 git 操作等）；强制 checkpoint 要求代理在行动前输出结构化推理块；认知重定向以自问形式约束语义类决策。另提供基于本地嵌入的向量记忆（无需 API key）、任务委派路由、仪表盘与进度追踪。由单人开发者构建，面向独立开发者并可扩展至团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层执行机制：hooks 机械拦截、强制 checkpoint、认知重定向
- 本地嵌入向量记忆，无需 API key 与云端
- 多模型委派：路由低成本任务到 worker 模型，Claude 不可用时切换 Gemini
- 6 大子系统按检测自动搭脚手架，可与其他工具共存

## 适用场景

- 拦截 AI 代理提交硬编码密钥或危险 git 操作
- 单人项目让代理在声明完成前强制做 done_check 核验
- 高成本任务自动委派给低成本 worker 模型
- 跨会话延续任务上下文避免从头开始

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: # PACT — Programmatic Agent Constraint Toolkit
> L5: **A framework for governing AI coding agents through infrastructure instead of instructions.**
> L29: PACT is a modular governance framework for AI coding agents (Claude Code, Cursor, Copilot Workspace, etc.). Use all
> L34: 1. **Mechanical Enforcement** — Shell hooks that block violations before they land.

## 星数曲线

```mermaid
xychart-beta
    title "jonathanmr22/pact 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d4920da4e662` · [字段定义](../../DATASET.md)*
