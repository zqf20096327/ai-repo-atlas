# ThinkFlowLab/openSkydive

⭐ 370 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**语音/文字/MCP 操控桌面的开源桌面 Agent，支持任意模型**

面向 macOS、Windows 与 Linux 的开源桌面 Agent 应用：用户说出或输入任务，Agent 通过点击与键入操作本机应用完成任务。模型可自选，包括通过 OpenRouter/OpenAI 的云端模型，或本机 Ollama、LM Studio 本地模型；Claude Code、Codex、Cursor 等 MCP 客户端也可经其 MCP server 驱动。提供 DMG/EXE/DEB 安装包与 SHA256 校验，内置 --doctor 设置检查命令，任务执行中可语音暂停/继续、触碰鼠标即暂停，付费/删除等操作前先询问。Mac 构建未经 Apple 公证，Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持任意模型：OpenRouter（默认）、OpenAI、Ollama、LM Studio 本地服务器
- MCP server 使 Claude Code、Codex、Cursor 等客户端可驱动桌面操作
- 单次模型调用执行多步操作，本地模型下可自行点击移动目标
- 语音/文字/MCP 三种输入方式，触碰鼠标暂停，Esc 两次停止

## 适用场景

- 用一句话让 Agent 代为填写表单、归档邮件等桌面操作
- 在本地跑 Ollama 模型离线驱动桌面自动化
- 通过 Claude Code 等 MCP 客户端远程控制这台电脑

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 405
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370]
```

2026-12-17 12 → 2026-12-26 370（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e3c4d92211eb` · [字段定义](../../DATASET.md)*
