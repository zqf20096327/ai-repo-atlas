# theBGuy/GitDesktop

⭐ 265 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**给开发者的键盘优先 Git 桌面客户端，AI 功能可选**

基于 Tauri 2 与 React 19 构建的开源 Git 桌面客户端，覆盖 Windows/macOS/Linux。在 staging、diff、分支、历史等基础 git 操作之外，内置 GitHub、GitLab、Bitbucket 三大托管的 PR/MR 生命周期、CI 查看与 issue 管理，并支持离线本地 PR 与 GitHub Actions 面板。AI 功能贯穿 commit 信息生成、代码审查与 CI 调试，由用户自选 provider（含本地模型），且可用一个开关隐藏全部 AI 界面。GitHub 访问通过 gh CLI 完成，不存储 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub/GitLab/Bitbucket 三托管的 PR、CI、issue 统一收件箱
- 离线本地 PR 与 GitHub Actions 运行面板（重跑/取消/触发）
- 可将任务交给 Claude Code、Codex、Copilot、opencode 等 coding agent，在隔离 worktree 或容器中执行
- 双向 MCP：引入自有 MCP server，或以只读方式向 Claude Desktop/Cursor/Claude Code 暴露仓库

## 适用场景

- 在一个应用内跨三个代码托管平台处理 PR 审查与合并
- 不用浏览器完成 GitHub Actions 的查看、重跑与失败日志排查
- 让 coding agent 在隔离环境中改代码，改动结果以分支或本地 PR 收回
- 偏好纯键盘操作且希望关闭所有 AI 功能的用户

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: GitDesktop is a free, open-source (Apache-2.0) Git client for Windows, macOS,
> L21: choose (local models included). It's also optional: one switch hides every AI
> L22: surface, leaving a keyboard-first Git client.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 247 --> 266
    line [248, 249, 251, 252, 253, 254, 256, 257, 258, 259, 261, 262, 263, 265]
```

2026-11-14 248 → 2026-12-13 265（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `6254e6f9f5cb` · [字段定义](../../DATASET.md)*
