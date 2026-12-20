# yeasy/ask

⭐ 28 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yeasy/ask) · 组织维护

**为多 agent 用户提供技能包的搜索、安装与安全审计 CLI**

一个用 Go 编写的 agent skills 包管理器：在项目中搜索、安装、卸载 skills 并自动同步到 Claude、Cursor、Codex 等 19 个 agent；通过 ask.lock 记录 commit 与内容哈希实现可复现安装；内置 61 条规则的安全扫描器、A-F 信任评分门控与 CI 集成，并提供 ask serve Web UI 与 Wails 桌面应用。面向使用多个 AI agent 的开发者，解决跨 agent 共享与审计第三方 skills 的问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次安装自动同步到 19 个 agent，无厂商锁定
- ask.lock 锁定 commit 与内容哈希，支持类似 npm ci 的可复现安装
- 61 条安全规则扫描 secrets、reverse shell、prompt injection 等，SARIF/JSON/HTML 报告
- 提供 Web UI、桌面应用与 GitHub Actions CI 门控

## 适用场景

- 在团队中跨 Claude Code 与 Cursor 共享同一套 skills
- 安装第三方 skill 前做安全扫描与信任评分
- 在 CI 中对 PR 里的 skills 变更做自动安全门禁

## 场景标签

 · 领域:AI 开发工具/包管理

## 证据(README 行号)

> L47: |**🤖 19 Agents, One CLI**|Install once, auto-sync to Claude, Cursor, Codex, Copilot, Windsurf, Gemini CLI, OpenClaw
> L48: |**📦 Reproducible Installs**|`ask.lock` pins the exact commit and a content hash of every skill. `ask lock-install`

## 星数曲线

```mermaid
xychart-beta
    title "yeasy/ask 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-20"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-21 27 → 2026-12-20 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e5cb6ac711ee` · [字段定义](../../DATASET.md)*
