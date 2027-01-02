# jrmy-dev/gitsu

⭐ 8 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jrmy-dev/gitsu) · [官网](https://gitsu.byjrmy.dev) · 个人维护

**跨平台桌面 Git 客户端：提交图、交互式 rebase、三方合并，无账号**

基于 Tauri 2 + Rust (libgit2) + SolidJS 构建的开源 Git 桌面客户端，覆盖 Windows/macOS/Linux。功能包括可缩放至大型历史的泳道提交图、行级暂存、三方合并工具、从提交图发起的交互式 rebase、stash/bisect/worktree/子模块/Git LFS、GitHub/GitLab/Bitbucket 的 PR 与 issues、集成终端。可选 AI 助手仅在点击时向用户配置的 provider（含本地 Ollama）发请求。安装包未签名，首次启动需绕过系统警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 泳道式提交图与全历史搜索、行级暂存
- 内置三方合并工具与冲突预测提示
- GitHub/GitLab/Bitbucket 的 PR 审查与 issues 集成
- 可选 AI 助手，支持本地 Ollama 与多家云 provider

## 适用场景

- 在图形界面完成 rebase、合并冲突解决等日常 Git 操作
- 在一个应用内管理多托管平台的 PR 与 issues
- 在终端旁并行运行编码 agent 会话

## 场景标签

 · 领域:开发者工具/Git

## 证据(README 行号)

> L13: It pairs a lane-based commit graph that scales to large histories with a complete everyday workflow: staging down t
> L19: Gitsu is free and MIT-licensed, runs on Windows, macOS and Linux, needs no account and sends no telemetry. On top o

## 星数曲线

```mermaid
xychart-beta
    title "jrmy-dev/gitsu 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 8]
```

2026-12-19 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b1f13cef4c27` · [字段定义](../../DATASET.md)*
