# NeuralNomadsAI/CodeNomad

⭐ 2,691 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**开发者的 OpenCode 原生 Rust 桌面客户端**

OpenCode 的原生 Rust 客户端，提供桌面、WebAssembly 浏览器与移动端工作区：通过 `codenomad-rs` 服务器与 OpenCode V2 引擎通信，覆盖多项目标签页、会话全历史检索、Git worktree 管理、递归 Mission 任务树、面板扩展（SideCar）、语音输入与远程配对。一套 Rust 代码面向 Windows/macOS/Linux/Android/iOS/Web 打包，运行时不需要 Node.js 或 npm。要求系统装有 OpenCode 2.4.2+，Linux 需 GTK 3 与 WebKitGTK 4.1 运行库，Git 为仓库功能所必需。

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

- 单一代码库产出 Windows/macOS/Linux/WebAssembly/Android/iOS 客户端，无需 Node.js 运行时
- 一个窗口内同时打开本地项目与多台配对远程服务器，支持 OpenTunnel 中继免开入站端口
- 递归 Missions 任务树：协调器向原生 OpenCode 会话委派有界任务，支持定时与事件驱动
- 沙箱 JS/TS 面板扩展与 SideCar，可嵌入第三方 Web 工具与 WebView 预览

## 适用场景

- 为 OpenCode 编码代理找一个原生桌面/移动工作区
- 在本地与远程服务器之间统一管理多个项目会话
- 用任务树把长时开发工作委派给无头代理执行
- 通过手机或浏览器远程接入开发机上的代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ## The Native Rust OpenCode Client for Developers
> L7: **CodeNomad 2.0** is a native **Rust** desktop, web, and mobile workspace for OpenCode, combining a GPU-accelerated 
> L103: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.5.1** recommended). Newer or custom version labels undergo 

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2674 --> 2692
    line [2675, 2676, 2678, 2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691]
```

2026-11-19 2,675 → 2026-12-18 2,691（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c0ba22e37dc0` · [字段定义](../../DATASET.md)*
