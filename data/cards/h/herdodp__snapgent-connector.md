# herdodp/snapgent-connector

⭐ 373 · JavaScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/herdodp/snapgent-connector) · [官网](https://herdodp.github.io/snapgent-connector/) · 个人维护

**把浏览器 AI 聊天接入 MCP 目标的连接器（扩展+本地桥接）**

由浏览器扩展与本地桥接程序组成：用户在受支持的 AI 聊天网站（ChatGPT、Claude、Gemini、Kimi 等 12 个站点）用自然语言描述任务，扩展识别聊天回复中的命令，经 WebSocket 转发给本地桥，桥再路由到所选 MCP 目标（VS Code/VSCodium 工作区、EffectCraft、FigCraft、Word .docx），并把结果回传聊天继续对话。无需 API key、订阅或登录。另提供 Windows 独立 Electron 版 Snapgent App，内置浏览器与桥接；支持 Chrome/Edge/Firefox，桥接需 Python 3.9+（Windows 自带可执行文件）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器扩展+本地桥接，将 AI 聊天命令经 MCP 路由到 VS Code 工作区
- 支持 12 个 AI 聊天站点，包括 ChatGPT、Claude、Gemini、Kimi、Grok、Qwen 等
- 可选连接 EffectCraft、FigCraft 与 office-word-mcp-server 生成/编辑 .docx
- Windows 独立 Electron 桌面版（Snapgent App）内置浏览器与桥接

## 适用场景

- 在浏览器里用常用 AI 聊天操作 VS Code 当前工作区写代码
- 让 AI 聊天直接创建或编辑 .docx 文档
- 在 AI 聊天中控制 EffectCraft/FigCraft 等应用

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: snapgentV3 is a browser extension plus a local bridge that connects a normal AI chat to **VS Code**. It automatical
> L49: 4. The **bridge** routes it to the VS Code MCP server.
> L90: ## `02` &nbsp; Supported AI providers

## 星数曲线

```mermaid
xychart-beta
    title "herdodp/snapgent-connector 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 36 --> 403
    line [66, 70, 74, 83, 85, 88, 107, 153, 188, 254, 279, 299, 313, 323, 333, 338, 341, 347, 353, 354, 360, 363, 365, 368, 373]
```

2026-10-31 66 → 2026-12-05 373（+307）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `826a246b0021` · [字段定义](../../DATASET.md)*
