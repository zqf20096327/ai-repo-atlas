# fox-in-the-box-ai/fox-in-the-box

⭐ 92 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/fox-in-the-box-ai/fox-in-the-box) · [官网](https://foxinthebox.io) · 组织维护

**自托管个人 AI 助手平台：一键安装本地运行的助手**

将 AI 助手（Hermes Agent、聊天界面、持久记忆、安全远程访问）打包为单一应用，在本地 Docker 容器中运行。用户粘贴 OpenRouter API key 或使用已装的 Ollama 本地模型即可开始对话；记忆默认开启，由 mem0 + Qdrant 在设备上计算嵌入。提供 Windows/macOS 安装包、Linux/macOS 安装脚本、Docker 命令与源码构建四种途径，需 Docker（Windows 需 WSL2 与 BIOS 虚拟化）。含 26 个斜杠命令、会话分支、MCP 集成与 Tailscale 远程访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 Hermes Agent 与 WebUI，浏览器引导式安装，无需终端
- 本地持久记忆：mem0 + Qdrant，嵌入由捆绑的 llama.cpp 模型在设备上计算
- 自动检测 Ollama，一键切换本地模型
- Tailscale 一键远程访问，无需端口转发

## 适用场景

- 在本机搭建不依赖云订阅的个人 AI 助手
- 通过手机或另一台电脑安全访问家中的助手
- 让助手跨会话记住偏好与项目上下文
- 用 Ollama 本地模型离线对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Fox in the Box bundles a full AI assistant — agent, chat UI, persistent memory, and secure remote access — into one
> L41: Fox in the Box runs a small private server on your computer inside something called a **Docker container** — think 
> L66: - Persistent memory across sessions, stored locally in **Qdrant** (vector DB) + **mem0** — **on by default** for fr

## 星数曲线

```mermaid
xychart-beta
    title "fox-in-the-box-ai/fox-in-the-box 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-17"]
    y-axis "stars" 87 --> 93
    line [89, 88, 89, 90, 91, 92, 92]
```

2026-11-18 89 → 2026-12-17 92（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4656efe0502d` · [字段定义](../../DATASET.md)*
