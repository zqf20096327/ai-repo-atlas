# contember/okena

⭐ 109 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/contember/okena) · [官网](https://www.okena.dev) · 组织维护

**用 Rust/GPUI 构建的终端复用器：多项目工作区与工作区恢复**

Okena 是基于 Rust 与 GPUI（Zed 编辑器 UI 框架的 retained-mode 构建）的原生终端复用器，提供分屏、标签页、可分离窗口、命令面板与工作区状态自动持久化。功能覆盖 alacritty_terminal 终端仿真、搜索、图片粘贴、会话持久化（dtach/tmux/screen 后端）、git worktree 管理、Docker Compose 服务面板、远程 HTTP/WebSocket 控制与移动端/Web 客户端。通过官方脚本安装于 macOS/Linux/Windows，内置自动更新与 SHA256 校验；也可用 cargo 从源码构建。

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

- 分屏、标签、可分离窗口与工作区自动保存/恢复
- 基于 dtach/tmux/screen 的会话持久化与自动检测
- git worktree 管理：创建、同步监视、关闭时 merge/stash
- Claude Code / Codex 状态与用量监控（设置中可选择性开启）

## 适用场景

- 在同一界面管理多个项目的终端、服务与 git worktree
- 重启应用后恢复此前的布局与终端状态
- 通过远程 API 或移动端/Web 客户端访问本地终端
- 监控 Claude Code 与 Codex 的状态和用量限额

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: A fast, native terminal multiplexer built in Rust with GPUI Fast, a retained-mode build of GPUI (the UI framework fr
> L112: ### AI Tool Integration
> L63: - **Session backends** - Keep terminals alive across app restarts using dtach, tmux, or screen (Unix)

## 星数曲线

```mermaid
xychart-beta
    title "contember/okena 星数(近 8 点)"
    x-axis ["2026-11-14", "2026-11-20", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 102 --> 110
    line [103, 104, 105, 106, 107, 108, 109, 109]
```

2026-11-14 103 → 2026-12-13 109（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `148d77f35938` · [字段定义](../../DATASET.md)*
