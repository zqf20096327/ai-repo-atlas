# NeuralNomadsAI/CodeNomad

⭐ 2,750 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**为开发者提供的 OpenCode 原生 Rust 客户端与工作区**

基于 Rust 与 Rune UI 框架的 OpenCode 桌面/Web/移动客户端，一套代码编译到 Windows、macOS、Linux、WebAssembly 浏览器、Android 与 iOS，运行时不依赖 Electron、Chromium 或 Node.js。提供本地与远程多后端工作区、递归 Missions 任务树、会话历史检索、Git worktree 管理、内嵌浏览器预览、语音输入与 JS/TS 面板扩展。需 OpenCode V2 2.6.7+ 作为引擎；桌面版提供安装包，服务器端提供脚本一键安装。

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

- 一套 Rust 代码覆盖桌面、浏览器、Android/iOS 六类平台
- 递归 Missions：以无头任务树将长任务委派给多个 OpenCode 会话
- 本地与远程多后端工作区，支持 OpenTunnel 中继免开入站端口
- 会话家族浏览、全历史检索与 Git worktree 切换

## 适用场景

- 在统一界面里管理多个项目的 AI 编码会话
- 把长任务拆解为任务树交给多个 agent 会话执行
- 通过手机或浏览器远程接入家里/服务器上的编码环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ## The Native Rust OpenCode Client for Developers
> L9: > OpenCode gives you the engine. CodeNomad gives you the workspace.
> L105: CodeNomad requires **OpenCode V2 2.6.7 or later**. Newer or custom version labels undergo authenticated `/openapi.

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2676 --> 2756
    line [2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691, 2711, 2712, 2717, 2723, 2724, 2729, 2735, 2737, 2740, 2746, 2748, 2750, 2750]
```

2026-12-04 2,683 → 2027-01-02 2,750（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `53429d7d6d60` · [字段定义](../../DATASET.md)*
