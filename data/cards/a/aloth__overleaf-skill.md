# aloth/overleaf-skill

⭐ 28 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aloth/overleaf-skill) · [官网](https://aloth.github.io/olcli/) · 个人维护

**让 AI 编程助手连接并操作 Overleaf LaTeX 项目的技能与 MCP 指南**

以 Agent Skill 与 MCP 形式连接 Claude Code、Codex、Cursor、Windsurf、OpenClaw 等助手到 Overleaf LaTeX 项目，底层依赖 aloth/olcli（CLI、Git remote helper、MCP server、TypeScript 库）。支持项目列表与编辑历史查询、本地与远端 diff、latexdiff 标注 PDF 生成、OT 实时编辑、review 评论读取、在线编译与 arXiv 打包导出；所有写入类 MCP 工具需用户确认。支持 Overleaf 免费版与自托管社区版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 MCP server 与 Agent Skill 两种接入形式，支持 5 类客户端
- 写入操作前展示变更并等待用户确认
- 支持 OT 实时编辑且不覆盖协作者改动
- 支持编译产物下载与 arXiv 提交打包流程

## 适用场景

- 让 AI 助手帮我同步与对比本地和 Overleaf 的论文修改
- 根据编译错误让 agent 循环修复 LaTeX 编译问题
- 从 Overleaf 一键打包论文与 bbl 文件提交 arXiv
- 与协作者共享 Overleaf 的同时用本地 agent 安全编辑

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: An Agent Skill and workflow guide for connecting AI assistants (**Claude Code**, **OpenAI Codex**, **Cursor**, **Win
> L11: Powered by **aloth/olcli** (MIT licensed) - CLI, native Git remote helper, MCP server with write confirmation, and 
> L20: |**Claude Code (MCP)**|`claude mcp add overleaf -- npx -y --package @aloth/olcli olcli-mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "aloth/overleaf-skill 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-14", "2026-12-22"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-23 26 → 2026-12-22 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3c427673b973` · [字段定义](../../DATASET.md)*
