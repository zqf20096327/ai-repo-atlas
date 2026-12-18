# contember/okena

⭐ 109 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/contember/okena) · [官网](https://www.okena.dev) · 组织维护

**面向开发者的 Rust 原生终端复用器，含工作区与 AI 工具集成**

基于 Rust 与 GPUI Fast（Zed 编辑器 UI 框架构建）的终端复用器，提供分屏、标签页、可分离窗口、命令面板、工作区持久化，以及 git worktree 管理、生命周期钩子、Docker Compose 服务管理、dtach/tmux/screen 会话后端。提供远程控制 API、移动端伴侣应用与 Web 客户端。AI 相关功能为可选集成：Claude Code 与 Codex 的状态及用量监控、图片粘贴到 TUI。通过三平台安装脚本安装，也可 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分屏/标签/可分离窗口/命令面板与自动工作区恢复
- Git worktree 项目管理与 30 秒同步监听
- dtach/tmux/screen 会话后端自动检测，跨重启保留终端
- 远程 HTTP/WebSocket API 与移动端、Web 伴侣客户端

## 适用场景

- 多项目并排管理终端布局并自动恢复工作区
- 通过 git worktree 组织并行开发分支
- 监控 Claude Code / Codex 的状态与用量额度
- 通过手机或浏览器远程接入本机终端

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: A fast, native terminal multiplexer built in Rust with GPUI Fast, a retained-mode build of GPUI (the UI framework fr
> L112: ### AI Tool Integration

## 星数曲线

```mermaid
xychart-beta
    title "contember/okena 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 102 --> 110
    line [103, 104, 105, 106, 107, 108, 109, 109]
```

2026-11-19 103 → 2026-12-18 109（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b9c2d3f5f716` · [字段定义](../../DATASET.md)*
