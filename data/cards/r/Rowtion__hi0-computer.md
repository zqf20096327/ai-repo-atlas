# Rowtion/hi0-computer

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Rowtion/hi0-computer) · [官网](https://hi0.app) · 个人维护 · 中文 README

**为 MCP agent 提供本地隔离 Linux 桌面沙箱**

在本地 micro-VM 内运行隔离 Linux 桌面，供 Claude Code、Codex 等 MCP 客户端驱动。桌面按窗口以纯 Wayland 流式输出（最高 120 FPS），agent 通过 4 工具的 Code Mode MCP 在容器内直接运行 Python/JavaScript 脚本（预导入 hi0 SDK），优先读取 DOM/AT-SPI 语义树而非逐像素点击；人类可随时一键锁定接管，配合双用户隔离与出口防火墙。提供 macOS/Windows 安装包，Linux 从源码运行；不支持 XWayland。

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

- 纯 Wayland 按窗口流式传输，最高 120 FPS，无 VNC
- Code Mode MCP 仅 4 个工具，agent 在容器内运行脚本（宣称减少 10–40× 轮次）
- 语义优先：CDP 读取 DOM 树、AT-SPI2 读取 GTK/Qt 控件，失败再回退坐标/截图
- epoch 门控 InputArbiter 保证人类即时接管优先

## 适用场景

- 让 Claude Code/Codex 等 agent 在隔离桌面中执行文件处理与 GUI 操作
- 运行时人工监督 agent 桌面操作并可即时接管
- 需要屏幕可见、可审计的 agent 计算机使用环境

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9:  An isolated Linux desktop sandbox for AI agents — streamed per-window over pure Wayland at up to 120 FPS and driven
> L18: **Hi0 Computer** gives external AI agents (Claude Code, Codex, Cursor, Antigravity, Windsurf, OpenCode, OpenClaw, G
> L41: Hi0 Computer exposes a compact 4-tool Code Mode surface over Streamable HTTP (`http://127.0.0.1:17700/mcp`) and std

## 星数曲线

```mermaid
xychart-beta
    title "Rowtion/hi0-computer 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-10 6 → 2027-01-01 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `aa9eb0d2bf69` · [字段定义](../../DATASET.md)*
