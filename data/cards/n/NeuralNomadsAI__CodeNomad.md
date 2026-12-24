# NeuralNomadsAI/CodeNomad

⭐ 2,729 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**OpenCode 的原生 Rust 多端客户端，为开发者提供编码 Agent 工作区**

CodeNomad 2.0 是面向 OpenCode 的原生 Rust 客户端，由 Rune UI 框架界面与独立 codenomad-rs 服务器组成，一套代码编译至 Windows、macOS、Linux、WebAssembly、Android、iOS，运行时不含 Electron、Chromium 或 Node.js。提供递归 Missions 任务树（playbook、定时与事件驱动）、会话历史搜索与 Git worktree 管理、内嵌 WebView 的 Agent 浏览器预览、语音输入、远程配对（直连 HTTPS 或 OpenTunnel）、可扩展面板与 SideCars。要求 OpenCode V2 2.6.7 及以上，后端主机需 Git；Linux 需 GTK 3 与 WebKitGTK 4.1 运行库。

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

- 一套 Rust 代码覆盖桌面/WebAssembly/Android/iOS，无 Electron 或 Node.js 运行时
- Recursive Missions 无头任务树：playbook、定时与事件驱动、子任务委派
- OpenTunnel 远程配对，无需开放入站端口或 SSH 隧道
- 沙箱 JS/TS 面板扩展与 SideCars 嵌入第三方 web 工具

## 适用场景

- 在同一窗口管理本地与多台远程服务器上的编码会话
- 用 Missions 把长耗时任务拆解为任务树委派给 OpenCode 会话
- 通过手机或平板配对远程控制开发主机上的 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ## The Native Rust OpenCode Client for Developers
> L7: **CodeNomad 2.0** is a native **Rust** desktop, web, and mobile workspace for OpenCode, combining a GPU-accelerated 
> L103: CodeNomad requires **OpenCode V2 2.6.7 or later**. Newer or custom version labels undergo authenticated `/openapi.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `339010f2ee23` · [字段定义](../../DATASET.md)*
