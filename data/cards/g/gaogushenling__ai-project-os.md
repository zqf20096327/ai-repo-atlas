# gaogushenling/ai-project-os

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/gaogushenling/ai-project-os) · [官网](https://gaogushenling.github.io/ai-project-os/) · 个人维护 · 中文 README

**给 AI 编码代理提供跨会话项目记忆与交接核对的 Git 协作系统**

以 Git 仓库为载体的 AI 编码协作底座：把项目规则、验证命令和交接记录写入 Git，提供 aios.py CLI 的 detect/init/doctor/handoff/relay/snapshot/benchmark 等命令，在会话切换或工具更换（Codex/Claude Code/Cursor）时核对上次登记文件的变化并标记需重测项。核心仅用 Python 标准库，需 Git 和 Python 3.11+，示例可离线运行，无需模型或密钥；推荐集成项不自动安装，需人工核对来源与许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交接记录保存于 Git，支持换人/换工具后核对上次验证过的文件
- benchmark 示例离线运行，无需模型或密钥
- 兼容已有 AGENTS.md，默认初始化只生成 8 个核心文件
- detect/init/doctor/handoff/relay 等 CLI 命令覆盖接入、体检与交接流程

## 适用场景

- AI 编码会话切换后确认哪些改动需要重新验证
- 团队内 Codex 与 Claude Code、Cursor 共享同一份项目记录
- 为已有 AGENTS.md 的项目补充交接与验收证据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI Project OS 把项目规则、验证命令和交接记录保存在 Git 仓库里。换人接手，或从 Codex 切到 Claude Code、Cursor，都能核对上次验证过的文件，知道哪些结论需要重新确认。
> L122: CI · Python 3.11+ · 核心仅用标准库 · Apache-2.0 · v3.4.0
> L126: 个人 AI 开发工作台千人千面。AI Project OS 提供轻量的项目级底座，以项目级协作层的形式存在。不同的 AI 工具、IDE 和开发环境共享同一份最小共同基础，用它来查阅项目事实、管理已引入的能力及其风险边界、保留必要


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ce4a81c7598d` · [字段定义](../../DATASET.md)*
