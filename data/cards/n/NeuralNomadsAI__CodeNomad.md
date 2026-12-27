# NeuralNomadsAI/CodeNomad

⭐ 2,737 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**开发者的 Rust 原生 OpenCode 客户端工作区**

基于 Rust 与 Rune UI 框架的 OpenCode 客户端，覆盖桌面、WebAssembly 浏览器与移动端，一套代码编译到 Windows、macOS、Linux、Android、iOS，运行时无需 Node.js/npm。核心是给 OpenCode 编码引擎提供工作区：会话管理与全历史搜索、Git worktree 切换、递归 Mission 任务树、嵌入式浏览器预览、语音输入、沙箱 JS/TS 面板扩展与 SideCars，支持通过 OpenTunnel 远程配对服务器。桌面端提供安装包，服务器端 codenomad-rs 有脚本一键安装；依赖外部 OpenCode V2（≥2.6.7）与可用的 Git。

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

- 一套 Rust 代码覆盖桌面/Web/Android/iOS，无 Electron 与 Node.js 运行时
- 递归 Missions 任务树：协调者向 OpenCode 会话分发有界子任务，支持定时与事件驱动
- 会话全历史搜索、分叉对话与 Git worktree 管理
- OpenTunnel 远程配对：无需开放入站端口即可连接远程服务器

## 适用场景

- 为本地项目的 OpenCode 编码会话提供桌面工作区界面
- 手机或浏览器远程连接家中/服务器上的 codenomad-rs 后端
- 用任务树把长时间编码任务拆解给多个 agent 会话执行
- 在多项目与多个 worktree 之间浏览和对比代码差异

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ## The Native Rust OpenCode Client for Developers
> L9: > OpenCode gives you the engine. CodeNomad gives you the workspace.
> L103: CodeNomad requires **OpenCode V2 2.6.7 or later**. Newer or custom version labels undergo authenticated `/openapi.

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2677 --> 2742
    line [2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691, 2711, 2712, 2717, 2723, 2724, 2729, 2735, 2737]
```

2026-11-28 2,683 → 2026-12-27 2,737（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6b21dae40301` · [字段定义](../../DATASET.md)*
