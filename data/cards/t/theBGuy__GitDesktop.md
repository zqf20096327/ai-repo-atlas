# theBGuy/GitDesktop

⭐ 261 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/theBGuy/GitDesktop) · [官网](https://gitdesktop.app) · 个人维护

**AI 原生键盘优先的 Git 桌面客户端，覆盖 PR/CI 全流程**

基于 Tauri 2 与 React 19 构建的跨平台开源 Git 客户端（Windows/macOS/Linux，Apache-2.0），保留 GitHub Desktop 的易用模型并扩展到任意远程：完整 PR 生命周期（评审、审批、合并）、离线本地 PR、GitHub/GitLab/Bitbucket 三方 CI、GitHub Actions 驾驶舱、issue 管理。AI 功能贯穿提交信息生成、代码评审与 CI 调试，支持本地模型且可通过开关完全隐藏 AI 界面。所有 GitHub 访问经 gh CLI，不存 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 应用内完成 PR 全生命周期，含离线本地 PR
- GitHub Actions 驾驶舱：过滤、重跑/取消/触发、失败日志与 AI 调试
- 将任务交给 Claude Code/Codex/Copilot/opencode，在隔离 worktree 或容器中运行
- 双向 MCP：引入自有服务器或以只读方式向 Claude Desktop/Cursor 暴露仓库

## 适用场景

- 不打开浏览器完成代码评审、审批与合并
- 一个收件箱统一管理跨仓库跨平台的 PR、issue 与评审请求
- 用键盘快捷键和命令面板操作 Git 工作流
- 需要隐藏 AI 功能时切换为纯键盘 Git 客户端

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: GitDesktop is a free, open-source (Apache-2.0) Git client for Windows, macOS,
> L20: AI runs through commits, reviews, and CI debugging, with the provider you
> L21: choose (local models included). It's also optional: one switch hides every AI

## 星数曲线

```mermaid
xychart-beta
    title "theBGuy/GitDesktop 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 246 --> 260
    line [247, 248, 249, 251, 252, 253, 254, 256, 257, 258, 259, 259]
```

2026-11-08 247 → 2026-12-08 259（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ece943c274d5` · [字段定义](../../DATASET.md)*
