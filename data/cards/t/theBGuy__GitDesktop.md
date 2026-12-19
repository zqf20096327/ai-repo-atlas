# theBGuy/GitDesktop

⭐ 271 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的跨平台 Git 桌面客户端，集成 PR/issue/Actions 与可选 AI**

基于 Tauri + React 的开源 Git 桌面客户端，覆盖 Windows/macOS/Linux。核心功能：暂存、diff、分支与历史管理，在应用内完成 GitHub、GitLab、Bitbucket 的完整 PR 流程（评审、checks、合并）、issue/Discussions/Projects 管理、GitHub Actions 运行控制与本地离线 PR。AI 部分可选：起草 commit 与 PR 描述、迭代式代码评审、CI 失败日志分析、托管编码 agent CLI，支持多家云 API 与本地 Ollama，可通过设置整体隐藏。安装需系统 git，各集成按需补 CLI/令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 应用内完成 GitHub/GitLab/Bitbucket PR 评审、checks 与合并
- 支持云 API、OpenAI 兼容端点与本地/LAN Ollama 的多供应商 AI 配置
- 双向 MCP：向 Claude Desktop/Cursor/Claude Code 暴露只读仓库
- API 密钥存于 OS keychain，含 Allowed hosts 与 AI 上下文排除规则

## 适用场景

- 不开浏览器完成跨多个代码托管的 PR 评审与合并
- 用 AI 从 diff 起草 commit 信息和 PR 描述
- 把失败的 CI 日志交给 AI 找根因和修复建议
- 在隔离 worktree 中托管 Claude Code/Codex 等 agent 任务

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: GitDesktop is a free, open-source Git client for Windows, macOS and Linux.
> L20: CI failures with the provider you choose, local models included. One switch
> L21: hides all of it.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 247 --> 273
    line [249, 251, 252, 253, 254, 256, 257, 258, 259, 261, 262, 263, 265, 266, 267, 271, 271]
```

2026-11-20 249 → 2026-12-19 271（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `439e68e6df1e` · [字段定义](../../DATASET.md)*
