# Roy3838/Observer

⭐ 1,829 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Roy3838/Observer) · [官网](https://observer-ai.com/) · 个人维护

**给 AI agent 做屏幕监控与唤醒提醒的本地微 agent 框架**

以 MCP 服务器与桌面/Web 应用的形式，为 Claude Code、OpenCode、Codex 等任意 MCP 客户端提供屏幕监控能力：agent 调用 wait_for 提出判断问题，本地小模型每 10 秒检查指定区域，条件满足即唤醒 agent，并通过语音电话、WhatsApp、SMS、Telegram、Discord、邮件等渠道通知用户。内置 Sensors（截图/摄像头/剪贴板/音频转写）与通知工具，支持 decision models 以概率回答问题，桌面应用自带 llama.cpp 可运行 GGUF 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 decision model 每 10 秒检查屏幕区域，条件变化时唤醒 agent
- 以 MCP 服务器接入任意 MCP 客户端，支持 HTTP 连接（含移动端）
- 7 类通知渠道工具：电话、WhatsApp、SMS、Telegram、Discord、邮件、pushover
- Sensors 覆盖截图、摄像头、剪贴板、麦克风与音频转写（Whisper）

## 适用场景

- 让 Claude Code 监控 Colab 训练，崩溃时自动修复并 Telegram 通知我
- Ansys/COMSOL 仿真跑完后自动导出结果并短信报告
- 应用新 UI 上线时自动截图并发到 Slack
- 长时间任务不再让 agent 空转烧 token 等待

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: It works with Claude Code, OpenCode, Codex, OpenClaw, Hermes or any MCP client.
> L61: 1. Your agent calls `wait_for("Is the training still running?")`, with a box around the part that matters.
> L69: **Desktop app (recommended):** download the latest release for macOS, Windows or Linux. It ships with llama.cpp, so

## 星数曲线

```mermaid
xychart-beta
    title "Roy3838/Observer 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1813 --> 1831
    line [1814, 1819, 1818, 1819, 1822, 1823, 1825, 1826, 1827, 1828, 1829, 1830, 1829, 1829]
```

2026-11-24 1,814 → 2026-12-23 1,829（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3c544dfb46e2` · [字段定义](../../DATASET.md)*
