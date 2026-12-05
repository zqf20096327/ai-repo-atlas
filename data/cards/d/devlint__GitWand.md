# devlint/GitWand

⭐ 201 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/devlint/GitWand) · [官网](https://gitwand.app) · 组织维护

**原生 Git 客户端：确定性冲突自动解决与 AI 辅助工作流**

基于 Tauri 2 与 Vue 3 的桌面 Git 客户端，覆盖暂存、提交、分支、推送/拉取等日常工作流；核心是冲突解决引擎，按模式注册表（12 个模式、8 个自动应用）自动处理琐碎冲突，其余以完整 trace 呈现给用户。自 v1.3 起 AI 参与分支命名、PR 撰写、hunk 级审查、语义 squash 与自然语言提交搜索；v2.8 起支持 MCP Agent Sessions 与集成终端中的 Claude Code/Codex 标签页。提供 macOS/Linux/Windows 安装包与 winget 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冲突解决引擎：12 个模式注册表，8 个自动应用，每个 hunk 携带 ConfidenceScore
- 跨 GitHub/GitLab/Bitbucket/Azure DevOps/Gitea/Forgejo 的 PR 浏览与内联审查
- Agent Sessions（MCP）与集成终端中的 claude/codex 标签页，可在隔离 worktree 中运行 AI 任务
- Git Tree 主视图以 SVG 渲染分支拓扑 DAG

## 适用场景

- 日常 Git 操作：暂存、提交、分支、推送/拉取与合并预览
- 合并前预判冲突结果，自动解决琐碎冲突、手动处理其余
- 在一个应用内完成多 forge 的 PR 创建与代码审查
- 在隔离 worktree 中一键启动 AI 编码任务并合并回结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast, native Git client with built-in smart conflict resolution
> L23: GitWand is a lightweight, native Git client built with Tauri 2 and Vue 3. It covers the full daily workflow — chang
> L99: Language (English, French, Spanish, Brazilian Portuguese, Simplified Chinese — OS auto-detected), theme (dark/light

## 星数曲线

```mermaid
xychart-beta
    title "devlint/GitWand 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 188 --> 202
    line [193, 189, 194, 195, 196, 197, 198, 199, 198, 199, 200, 199, 201, 201]
```

2026-11-02 193 → 2026-12-05 201（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7adeb7290d16` · [字段定义](../../DATASET.md)*
