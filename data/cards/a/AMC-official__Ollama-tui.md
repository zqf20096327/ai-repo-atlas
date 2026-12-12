# AMC-official/Ollama-tui

⭐ 3 · Go · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/AMC-official/Ollama-tui) · [官网](https://github.com/AMC-official/Ollama-tui/releases) · 个人维护

**为 Ollama 提供键盘优先的终端聊天客户端（TUI）**

用 Go 编写的 Ollama 终端前端，在终端内提供原生聊天界面：Markdown 渲染、流式输出、会话分支与 JSON 历史保存、Vim 式导航。除 Ollama 外可切换 OpenRouter 与 OpenAI 后端，支持 API key 配置、模型拉取与删除、远程 Ollama 服务器连接。内置本地只读工具调用（计算、时间、文件读取）、文本与图片附件、思考过程查看与 GPU/CPU 负载显示。通过 git clone 加安装脚本部署，或使用各平台预编译二进制；仅用云端后端时无需安装 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama/OpenRouter/OpenAI 三后端切换，聊天历史可保留
- 内置模型管理器：拉取、删除模型并显示进度与速度
- 本地只读工具调用（计算/时间/文件读取），限制路径与轮数
- 文本与图片附件、终端内图片查看、思考过程查看

## 适用场景

- 在终端中与本地 Ollama 模型对话而无需浏览器或 Electron 应用
- 同一界面管理本地模型与云端 API 模型
- 从手机或笔记本连接局域网内另一台机器上的 Ollama 服务器

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: Ollama-TUI is a fast, keyboard-first terminal client for Ollama built entirely in Go. It also talks to **OpenRouter
> L55: * **Native & Fast:** Built with Bubble Tea and Lipgloss. No web wrappers, no Electron, just pure terminal speed.

## 星数曲线

```mermaid
xychart-beta
    title "AMC-official/Ollama-tui 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `30a10370b156` · [字段定义](../../DATASET.md)*
