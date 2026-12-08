# Rowtion/hi0

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Rowtion/hi0) · [官网](https://hi0.app) · 个人维护

**为 MCP agent 提供隔离 Linux 桌面沙箱并按窗口流式呈现**

Hi0 在本地 micro-VM 中运行一个隔离的 Linux 桌面，供 Claude Code、Codex 等外部 MCP 客户端操作真实 GUI 应用：通过无头 Wayland 合成器按窗口以 120 FPS 流式输出，提供 12 个 MCP 工具（应用/窗口管理、UI 观察、指针、键入、截图、shell、文件、人工接管）。UI 观察优先读取 DOM/AT-SPI2 语义树，再回退截图；顶栏锁定输入可立即阻断 agent，凭证存于系统钥匙串不向 agent 暴露明文。当前为早期版本 v0.1.7，macOS 无硬件 GPU，不支持 X11 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 个 MCP 工具覆盖应用启动、UI 观察/操作、shell 与人工接管
- Wayland 合成器按窗口 120 FPS 流式输出，无 VNC
- ui_observe 优先 CDP/AT-SPI2 语义树，回退无损截图
- 人类可一键接管并使旧元素引用失效（epoch 机制）

## 适用场景

- 让 agent 在隔离桌面里操作 VS Code、Chromium 等真实 GUI 应用
- 调试/演示 computer-use 类 agent 的桌面操作过程
- 需要人工随时接管并锁定 agent 输入的场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A local Linux desktop sandbox for MCP agents, streamed per-window over Wayland at 120 FPS.
> L18: Hi0 gives external AI agents (Claude Code, Codex, Grok Build, Antigravity, OpenClaw, and other MCP clients) their o
> L67: Hi0 exposes 12 tools over Streamable HTTP (`http://127.0.0.1:17700/mcp`) and stdio (`@hi0/mcp-server`):

## 星数曲线

```mermaid
xychart-beta
    title "Rowtion/hi0 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-07 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `89412691c33e` · [字段定义](../../DATASET.md)*
