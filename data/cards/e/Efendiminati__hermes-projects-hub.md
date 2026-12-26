# Efendiminati/hermes-projects-hub

⭐ 3 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Efendiminati/hermes-projects-hub) · 个人维护

**为 Hermes Desktop 提供 Claude Projects 式项目工作区插件**

以 Hermes Desktop UI 插件、dashboard 后端 API 与 Hermes Skill 三合一形式发布，实现 Claude Desktop Projects 式的项目工作区并做 Hermes 原生扩展：项目网格（搜索/过滤/星标/本地仓库扫描导入/Git 分支与脏文件徽章）、双栏工作区（会话创建、本地 RAG 知识检索、Kanban 任务）、写入 .hermes.md/AGENTS.md/CLAUDE.md 指令与 MEMORY.md 记忆、知识片段固定仓库文件。零出站网络调用、零遥测、无需 API key；MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sidebar Projects 标签 + ⌘K 命令与 Alt+Mod+P 快捷键
- 写入真实 .hermes.md / AGENTS.md / CLAUDE.md 并由 Hermes、Claude Code、Codex 自动注入
- 本地 RAG 知识检索与 pin 仓库文件的零重复知识库
- 扫描本地常见代码目录自动发现未注册仓库，读取 Git 分支与脏文件数

## 适用场景

- 在 Hermes Desktop 中按项目组织会话、指令与知识库
- 为项目维护 .hermes.md/AGENTS.md 指令和 MEMORY.md 记忆
- 用 Kanban 与知识片段配合 agent 管理开发任务

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: Claude Desktop **Projects** feature-parity + Hermes-native upgrades — packaged as a combined **Hermes Desktop UI plu
> L10:  - **Left**: inline *Start a new chat in project* composer (creates session rooted in project `cwd` + submits promp
> L16: - **CLI Helper**: `scripts/project_ctl.py` for agents and terminal workflows.

## 星数曲线

```mermaid
xychart-beta
    title "Efendiminati/hermes-projects-hub 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4d1f8d97423e` · [字段定义](../../DATASET.md)*
