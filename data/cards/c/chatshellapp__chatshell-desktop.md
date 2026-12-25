# chatshellapp/chatshell-desktop

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/chatshellapp/chatshell-desktop) · [官网](https://chatshell.app) · 组织维护

**桌面 AI 客户端：让任意云端或本地模型使用搜索、文件与 shell**

基于 Rust/Tauri 的跨平台（macOS/Windows/Linux）桌面应用，用户接入云模型 API key 或通过 Ollama/LM Studio 配置本地模型后，可让模型执行网页搜索、页面抓取、文件读写和 shell 命令；这些工具内置，无需插件或 MCP 服务器，MCP 为可选扩展。权限分 Auto/Ask/Yolo 三档，Ask 与 Auto 模式下命令在 OS 沙箱（Seatbelt/bubblewrap）中运行，危险命令一律拦截。对话存储在本地 SQLite，API key 用 AES-256-GCM 加密。安装方式为下载安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置搜索/抓取/文件编辑/shell 工具，无需插件或 MCP 服务器，搜索默认 DuckDuckGo 无需 API key
- Auto 模式由审查模型检查高风险动作，Ask/Yolo 模式可切换；shell 命令运行在 macOS Seatbelt / Linux bubblewrap 沙箱
- 本地模型经 Ollama 或 LM Studio 接入，云端模型使用用户自有 API key
- 对话存本地 SQLite，密钥 AES-256-GCM 加密并存放于系统凭证库

## 适用场景

- 让云端或本地 AI 帮我检索资料、对比商品并整理结论
- 用自然语言整理下载文件夹，移动前逐项确认
- 附加 PDF/CSV 等文件让模型分析并生成图表
- 通过 MCP 或 skills 扩展接入自有工具链

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Give any AI model, cloud or local, web search, file access, and a shell on your desktop, with nothing extra to set u
> L9: Connect a cloud AI provider or a local model, then use it to research topics, work with files, and run commands. Bui
> L30: - **Bring any model:** Connect cloud providers with your own API key, or run local models through Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "chatshellapp/chatshell-desktop 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-11-26 26 → 2026-12-25 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5dd1706fb0b9` · [字段定义](../../DATASET.md)*
