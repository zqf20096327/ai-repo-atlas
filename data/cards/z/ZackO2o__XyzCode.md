# ZackO2o/XyzCode

⭐ 75 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZackO2o/XyzCode) · [官网](https://github.com/ZackO2o/dsh-focusdeck#readme) · 个人维护 · 中文 README

**纯 Rust 原生 AI 编码工作台：后台代理在 Git Worktree 隔离执行并审批合并**

纯 Rust 编写的桌面 AI 编码工作台（egui GPU UI + tokio + 内嵌 SQLite），单二进制约 9.58 MB，无 Electron/Node/Python 运行时。核心机制：后台 Steward 代理在隔离的 Git Worktree 中执行任务，产出精简决策卡片供用户在 L2 审批驾驶舱查看内联 Diff，经键盘批准并支持 15 秒撤销合并；提供 6 级思考强度、三档执行权限、27 种职业模板、本地加密密钥库与双向 MCP 支持。预编译包覆盖 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 Steward 代理在隔离 Git Worktree 中执行，决策卡片带内联 Diff 与 15 秒撤销合并
- 6 级思考强度（Off–Max）与 Workspace/Full Access/Read-Only 权限一键切换
- 自动检测本地 API key 与已装 CLI（claude/codex/gemini/ollama 等）
- 支持 MCP（mcpServers JSON）、plugin.json、SKILL.md 与 VSIX 插件，带安装前安全审计

## 适用场景

- 让后台代理在隔离分支并行改代码，我逐张审批合并
- 本地优先的 AI 编码客户端，隐私敏感场景下管理密钥与权限
- 给不同职业（视频/法务/金融等）配置专属词汇与交付物模板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### One **9.5 MB** Pure-Rust Native AI Focus Workbench — Zero Electron, Zero Node, Zero Bloat.
> L36: **XyzCode** is built from scratch in **100% Pure Rust (`egui` GPU + `tokio` + embedded SQLite WAL/FTS5 + pure-Rust 
> L39: - **Focus Approval Cockpit (L2)**: Background Steward agents work silently inside isolated Git Worktrees and surfac

## 星数曲线

```mermaid
xychart-beta
    title "ZackO2o/XyzCode 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 58 --> 76
    line [59, 75]
```

2026-12-31 59 → 2027-01-01 75（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `13037685c082` · [字段定义](../../DATASET.md)*
