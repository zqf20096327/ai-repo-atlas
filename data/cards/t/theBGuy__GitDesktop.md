# theBGuy/GitDesktop

⭐ 273 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的 Git 桌面客户端，集成 PR/Issue/Actions 与可选 AI 辅助**

基于 Tauri + React 的开源 Git 桌面客户端，覆盖 Windows/macOS/Linux。核心是 Git 操作（staging、diff、分支、交互式 rebase、worktree）与 GitHub/GitLab/Bitbucket 的完整 PR 流程（review、checks、merge）、Issue、Discussion、Projects 与 Actions 管理。AI 部分提供提交信息与 PR 描述生成、代码评审、CI 失败日志分析，以及对接 Claude Code、Codex、Copilot 等 coding agent CLI 的受限会话；可在设置中隐藏全部 AI 功能，key 存于 OS keychain。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub/GitLab/Bitbucket 的 PR 评审、checks 与合并在应用内完成，无需浏览器
- 本地离线 PR：任意两分支离线评审后发布为真实 PR
- AI provider 可选云端 API、OpenAI 兼容端点、本地/局域网 Ollama 或 agent CLI
- MCP 双向支持：向 agent 会话提供 MCP 服务器，或以只读方式暴露仓库

## 适用场景

- 在一个应用里处理多平台 Git 托管的 PR、Issue 与 CI
- 用 AI 起草提交信息和 PR 描述，并可随时整体关闭 AI 功能
- 让 coding agent 在独立 worktree 中做有护栏的代码修改

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: GitDesktop is a free, open-source Git client for Windows, macOS and Linux.
> L19: Bitbucket without a browser tab. AI drafts commits, reviews code and explains
> L130: - **Hide AI features** (Settings → General) hides every AI surface, mutes AI

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 251 --> 275
    line [253, 254, 256, 257, 258, 259, 261, 262, 263, 265, 266, 267, 271, 270, 271, 272, 273, 273]
```

2026-11-28 253 → 2026-12-27 273（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f2316f25bc62` · [字段定义](../../DATASET.md)*
