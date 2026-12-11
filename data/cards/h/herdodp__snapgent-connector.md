# herdodp/snapgent-connector

⭐ 384 · JavaScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/herdodp/snapgent-connector) · [官网](https://herdodp.github.io/snapgent-connector/) · 个人维护

**将网页 AI 聊天接入 VS Code 等 MCP 目标的浏览器扩展与本地桥**

snapgentV3 由浏览器扩展与本地桥组成：用户在支持的 AI 聊天网页中用自然语言描述任务，扩展检测 AI 回复中的 snapgent 命令，经 WebSocket 转发给本地 bridge，再路由到所选 MCP 目标（VS Code 工作区、Word 文档、FigCraft、EffectCraft 等），结果回传聊天。支持 VS Code/VSCodium/Code-OSS，提供 Windows Electron 独立桌面版（内置 AI 浏览器与 bridge），无需 API key、订阅或登录。扩展端需手动加载（Chrome/Firefox 开发者模式）；macOS/Linux 桥需 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展 + 本地 WebSocket 桥 + MCP 目标的三段式架构
- 支持 12 个 AI 聊天站点（ChatGPT、Claude、Gemini、Kimi、Qwen 等）
- MCP 目标可选 VS Code、Word（.docx）、FigCraft、EffectCraft、Roblox Studio
- Windows Electron 独立桌面版免装 Chrome/Python/Node.js

## 适用场景

- 在 ChatGPT/Claude 网页聊天里直接驱动 VS Code 改代码
- 通过 AI 聊天生成和编辑 Word 文档而无需安装 Word
- 在 Roblox Studio 场景下通过 MCP 目标执行 AI 指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: snapgentV3 is a browser extension plus a local bridge that connects a normal AI chat to **VS Code**. It automatical
> L40: ┌─────────────┐     plain-text      ┌──────────────────┐    WebSocket    ┌────────────┐    MCP    ┌────────────────
> L90: ## `02` &nbsp; Supported AI providers

## 星数曲线

```mermaid
xychart-beta
    title "herdodp/snapgent-connector 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 56 --> 413
    line [85, 88, 107, 153, 188, 254, 279, 299, 313, 323, 333, 338, 341, 347, 353, 354, 360, 363, 365, 368, 373, 374, 377, 380, 384, 384]
```

2026-11-12 85 → 2026-12-11 384（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `78cbbc156c8d` · [字段定义](../../DATASET.md)*
