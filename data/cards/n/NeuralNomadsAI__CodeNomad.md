# NeuralNomadsAI/CodeNomad

⭐ 2,724 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**开发者的原生 Rust OpenCode 客户端，覆盖桌面/网页/移动端**

CodeNomad 是面向 OpenCode 编码代理的客户端工作区，用一套 Rust 代码库构建 Windows/macOS/Linux 桌面应用、WebAssembly 浏览器版和 Android/iOS 移动端，不含 Electron/Chromium/Node.js 运行时。核心机制包括：连接本地或远程 codenomad-rs 服务器组成多后端工作区、递归 Missions 任务树调度 OpenCode 会话、会话全历史搜索与 Git worktree 管理、嵌入式 WebView 代理预览、语音输入，以及沙箱 JS/TS 面板扩展。运行需外部 OpenCode V2 CLI（≥2.4.2）与 Git。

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

- 一套 Rust 代码库覆盖桌面、WebAssembly、Android、iOS 六种平台
- 递归 Missions 任务树以无头方式编排 OpenCode 会话
- OpenTunnel 远程配对：无需开放入站端口或 SSH 隧道
- 会话全历史搜索、Git worktree 管理与分屏 diff 查看

## 适用场景

- 在桌面/手机上远程操作服务器上的 OpenCode 编码会话
- 用任务树把长时开发任务拆解给多个代理会话执行
- 跨项目/worktree 集中管理代理会话历史与 diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ## The Native Rust OpenCode Client for Developers
> L9: > OpenCode gives you the engine. CodeNomad gives you the workspace.
> L103: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.6.7** recommended). Newer or custom version labels undergo 

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2676 --> 2728
    line [2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691, 2711, 2712, 2717, 2723, 2724]
```

2026-11-25 2,680 → 2026-12-24 2,724（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ec2d04de201f` · [字段定义](../../DATASET.md)*
