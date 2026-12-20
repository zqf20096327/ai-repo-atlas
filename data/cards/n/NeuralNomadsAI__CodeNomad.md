# NeuralNomadsAI/CodeNomad

⭐ 2,712 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NeuralNomadsAI/CodeNomad) · [官网](https://codenomad.neuralnomadsai.org/) · 组织维护

**给开发者的 OpenCode 原生 Rust 客户端/工作区**

以 Rust 编写的 OpenCode 桌面/网页/移动工作区，一个代码库覆盖 Windows、macOS、Linux、WebAssembly 浏览器、Android 与 iOS，运行时不含 Electron/Chromium/Node.js。核心机制：桌面包内捆绑 codenomad-rs 服务器与 OpenCode 插件，通过共享 OpenCode 服务管理会话与消息；提供递归 Missions 任务树、全历史搜索、Git worktree 管理、面板扩展（SideCars）、语音输入，以及经 OpenTunnel 中继或直连 HTTPS 的远程配对。要求 OpenCode V2 2.4.2+，Git 需对后端可用。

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

- 一个 Rust 代码库构建桌面/WebAssembly/Android/iOS 多端，运行时无 Node.js 依赖
- 递归 Missions 任务树，协调器将任务委派给原生 OpenCode 会话
- 单窗口内混合本地与多个配对远程服务器的多后端工作区
- OpenTunnel 中继远程配对，无需开放入站端口或 SSH 隧道

## 适用场景

- 在一个工作区里管理多个项目的编码 Agent 会话与 Git worktree
- 把长任务拆解给 Missions 任务树无头执行
- 通过手机或浏览器远程连接家里的开发服务器
- 在右侧面板嵌入 VSCode 等可信 Web 工具作为 SideCar

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **CodeNomad 2.0** is a native **Rust** desktop, web, and mobile workspace for OpenCode, combining a GPU-accelerated 
> L103: CodeNomad requires **OpenCode V2 2.4.2 or later** (**2.6.4** recommended). Newer or custom version labels undergo 
> L105: - **One shared OpenCode service** owns sessions and messages. Closing a CodeNomad tab, window, or backend leaves t

## 星数曲线

```mermaid
xychart-beta
    title "NeuralNomadsAI/CodeNomad 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2675 --> 2715
    line [2678, 2680, 2682, 2683, 2682, 2684, 2683, 2684, 2685, 2686, 2682, 2683, 2684, 2683, 2691, 2711, 2712]
```

2026-11-21 2,678 → 2026-12-20 2,712（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3a9a6eea935f` · [字段定义](../../DATASET.md)*
