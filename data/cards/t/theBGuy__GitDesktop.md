# theBGuy/GitDesktop

⭐ 274 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**键盘优先的 AI Git 桌面客户端：在应用内完成 PR 全流程**

基于 Tauri + React 的跨平台（Windows/macOS/Linux）开源 Git 桌面客户端，覆盖暂存、diff、分支、history 管理，可在应用内完成 GitHub/GitLab/Bitbucket 的 PR 审查、检查与合并，并集成 issues、Discussions、Jira、GitHub Actions 管理。AI 部分提供基于 diff 的提交信息与 PR 描述起草、迭代式代码审查、CI 失败日志根因分析，并可作为宿主驱动 Claude Code、Codex 等编码 agent CLI；支持多 AI 提供商与本地模型，可一键隐藏全部 AI 功能。安装依赖系统 git，GitHub/GitLab 功能分别经 gh/glab CLI 鉴权。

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

- 在应用内完成 GitHub/GitLab/Bitbucket 的 PR 审查、检查与合并
- AI 提交信息/PR 描述起草、迭代审查、CI 失败根因分析
- 可驱动 Claude Code、Codex、Copilot、opencode 等 agent CLI 并带权限护栏
- 双向 MCP 支持：向会话提供 MCP 服务器，或以只读方式暴露仓库给其他工具

## 适用场景

- 不开浏览器完成 PR 的 review、check 跟踪与合并
- 让 AI 根据 diff 起草提交信息与 PR 描述
- 分析失败的 CI 日志找出根因与修复方案
- 在单一收件箱中管理跨多个仓库的 PR、审查请求与 issue

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: GitDesktop is a free, open-source Git client for Windows, macOS and Linux.
> L20: CI failures with the provider you choose, local models included. One switch
> L21: hides all of it.

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 252 --> 276
    line [254, 256, 257, 258, 259, 261, 262, 263, 265, 266, 267, 271, 270, 271, 272, 273, 274, 274]
```

2026-12-02 254 → 2026-12-31 274（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `302a02e25ad2` · [字段定义](../../DATASET.md)*
