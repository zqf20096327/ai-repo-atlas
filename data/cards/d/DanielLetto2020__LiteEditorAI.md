# DanielLetto2020/LiteEditorAI

⭐ 19 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/DanielLetto2020/LiteEditorAI) · [官网](https://lite-editor-ai.ru) · 个人维护 · 中文 README

**给监督 AI 编程 agent 的开发者的终端优先桌面工作台**

面向以 Claude Code、Codex、Gemini CLI 等 agent 为主的开发工作流：终端优先的 Electron 桌面应用，用红绿灯状态追踪多个项目中各 agent 的运行/等待/完成状态，并提供轻量 IDE 编辑器、Git 分支图、CLAUDE.md 上下文管理与本地历史回滚。通过本地 Unix socket hub 与每标签页令牌实现 Zero-Trust MCP 资源接入（数据库/服务器/容器等 10 个只读工具包），内置 Quorum v3 研发实验模块与 26 个开发模块。当前为 alpha，提供 deb/便携包与源码运行，支持英/俄/中三语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多项目多 agent 实时状态灯：working/waiting/done，Claude Code 经会话状态文件、agy 经 OSC 7501 协议读取
- Zero-Trust MCP Hub：每标签页注入加密令牌，Human-in-the-Loop 审批卡与 noCloud 敏感数据出云拦截
- 轻量 IDE + Git 图与 agent 审查模式、本地文件历史回滚
- Quorum v3 内置 R&D Lab：假设树、A/B 对决、看板与 4 层项目记忆

## 适用场景

- 同时跑三四个 AI agent 时追踪谁在等我确认、谁卡住了
- 审查 agent 改动的代码并按 hunk 回滚未提交的修改
- 给终端 agent 安全地暴露数据库/容器等资源而不共享密码
- 把 CLAUDE.md 按段管理 token 占用并保留编辑历史

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A terminal-first desktop workspace for developers who **supervise AI coding agents**
> L38: LiteEditorAI puts the terminal first and keeps everything else exactly one keystroke away.
> L115: ### 4. Zero-Trust MCP Hub & MCP Store

## 星数曲线

```mermaid
xychart-beta
    title "DanielLetto2020/LiteEditorAI 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `32527a097111` · [字段定义](../../DATASET.md)*
