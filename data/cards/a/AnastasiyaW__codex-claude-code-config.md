# AnastasiyaW/codex-claude-code-config

⭐ 220 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AnastasiyaW/codex-claude-code-config) · 个人维护

**给 Claude Code/Codex 编码 agent 的配置套件：原则、钩子与技能**

一套面向 Claude Code、Codex 等编码 agent 的配置工具包，包含架构原则、强制执行的 hooks、技能、可直接套用的规则、启动模板与动态工作流命令。支持三种安装方式：Claude Code 插件市场、全局安装、项目本地安装，并按项目类型（Web 应用、ML 流水线、多 agent 会话等）给出最小安装组合。配套文档记录每条规则来源的事件复盘（Notes 章节），另附带属工具 Crossweft 用于检查手写连接两侧的一致性。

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

- 三种安装路径：Claude Code 插件市场、全局 hooks+skills、项目本地 .claude 目录
- 5 个安全默认 hooks（破坏性命令、密钥泄漏、git 破坏性操作等）
- 按项目类型给出最小可行安装组合的对照表
- 每条规则附带事件复盘文档，说明测量依据与修复未覆盖的部分

## 适用场景

- 为团队项目配置一套开箱即用的编码 agent 安全钩子
- 让 agent 在新项目会话中直接使用已验证的工作模式
- 管理多个并行 agent 会话与子 agent 协作

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A practical configuration kit for Claude Code, Codex, and other coding agents. It contains architectural principles,
> L7: This is not a collection of tips. It is a **system** that teaches your agent *how to work* - when to use one agent v
> L34: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "AnastasiyaW/codex-claude-code-config 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24"]
    y-axis "stars" 214 --> 221
    line [215, 216, 217, 218, 219, 220, 219, 220, 220]
```

2026-11-25 215 → 2026-12-24 220（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `5d23de4b6cd0` · [字段定义](../../DATASET.md)*
