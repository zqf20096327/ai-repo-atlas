# ThinkFlowLab/openSkydive

⭐ 412 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面代理：语音/文本/MCP 驱动电脑操作，支持任意模型**

开源的桌面代理应用（自称 OpenAI Skydive 的开源替代），覆盖 macOS、Windows 与 Linux。用户说出或输入任务，代理在应用中点击和键入以完成操作。可接入云端模型（OpenRouter 默认、OpenAI）、本地模型（Ollama、LM Studio），Claude Code、Codex、Cursor 等 MCP 客户端也可驱动。提供安装包、SHA256 校验、--doctor 设置检查命令，macOS 需授予辅助功能与屏幕录制权限，Linux 需 X11 会话。Mac 构建未经 Apple 公证，Windows 安装器未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音、文本或 MCP 客户端三种方式驱动桌面操作
- 支持云端与本地模型：OpenRouter、OpenAI、Ollama、LM Studio
- 单次模型调用执行多步操作，本地模型可自主点击移动目标
- 提供 --doctor 设置自检与 SHA256 下载校验

## 适用场景

- 用语音或文本让代理代我点击和键入完成任务
- 用本地 Ollama 模型离线控制我的电脑
- 让 Claude Code 或 Cursor 等 MCP 客户端操作桌面应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 452
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370, 412]
```

2026-12-17 12 → 2026-12-27 412（+400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4445919c0b62` · [字段定义](../../DATASET.md)*
