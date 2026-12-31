# ThinkFlowLab/openSkydive

⭐ 536 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面 Agent：语音/文字/MCP 指挥电脑操作**

免费的开源桌面 Agent，覆盖 macOS、Windows 与 Linux：用户说出或输入任务，Agent 在应用中代替点击和键入来完成操作。模型可自选，包括本地运行的 Ollama 或 LM Studio，也支持 OpenRouter/OpenAI 云端；并可作为 MCP server 被 Claude Code、Codex、Cursor 等客户端驱动。提供 DMG/EXE/deb 安装包，含 --doctor 设置自检、Demo 脚本演示与多 provider 连接配置；Mac 需授予辅助功能与屏幕录制权限，Linux 需 X11 会话。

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

- 支持语音、文字与 MCP 三种方式驱动桌面操作
- 模型可自选：云端 API 或本机 Ollama/LM Studio
- 单次模型调用执行多步操作（区别于逐步截图的传统 agent）
- 提供 --doctor 自检命令与 SHA256 下载校验

## 适用场景

- 用一句话让 Agent 帮我操作桌面应用完成任务
- 断网或隐私场景下用本地模型控制电脑
- 让 Claude Code 等 MCP 客户端接管我的桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L121: |OpenRouter (default)|`qwen/qwen4-35b-a3b`|OpenRouter API key|

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 588
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370, 412, 437, 512, 536]
```

2026-12-17 12 → 2026-12-31 536（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `00f9f506fe55` · [字段定义](../../DATASET.md)*
