# Roy3838/Observer

⭐ 1,826 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Roy3838/Observer) · [官网](https://observer-ai.com/) · 个人维护

**用本地模型监控屏幕/摄像头/音频并触发动作的微 agent 框架**

Observer 是一个部署微 agent 的框架：agent 在循环（Sensors → Model → Code）中持续读取屏幕截图、摄像头帧、剪贴板、麦克风/音频转录（经 Whisper 转录）等传感器输入，由本地模型判断后执行 JavaScript 代码动作（邮件、Telegram、电话、短信等通知工具，视频录制、手机锁定）。支持 Web 版（浏览器内运行模型）、桌面版（内置 llama.cpp，可跑任意 GGUF+mmproj 模型）、以及 MCP 模式供 Claude Code 等 MCP 客户端构建和运行微 agent，还可连接任意 OpenAI 兼容模型端点。自托管 Docker 路径已标记弃用。许可证 AGPLv3。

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

- 微 agent 循环：传感器（$SCREEN/$CAMERA/$MICROPHONE 等）→ 模型 → 代码
- 决策模型：以概率回答类型化问题（noul/choice/score），不生成文本
- 内置 llama.cpp，可运行任意 GGUF+mmproj 模型，支持自定义 OpenAI 兼容端点
- MCP 模式：Claude Code 等 MCP 客户端可直接构建和运行微 agent

## 适用场景

- 训练/渲染/下载等长时间任务结束时自动打电话或发消息通知我
- 监控屏幕活动，检测到分心时通过 WhatsApp 提醒
- 摄像头监测房间是否有人，超过阈值自动发送 Telegram 告警
- 在 Claude Code 中为 agent 添加'监控任意事件'的能力

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Observer is a framework that deploys micro-agents that monitor your screen, camera and audio, and take action when s
> L54: **Desktop app (recommended):** download the latest release for macOS, Windows or Linux. It ships with llama.cpp, so
> L28: Let Claude Code, OpenClaw, Hermes, (or any MCP client) build and run your micro-agents.

## 星数曲线

```mermaid
xychart-beta
    title "Roy3838/Observer 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1798 --> 1828
    line [1800, 1803, 1804, 1808, 1811, 1813, 1815, 1814, 1819, 1818, 1819, 1822, 1823, 1825, 1826, 1826]
```

2026-11-13 1,800 → 2026-12-12 1,826（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ffbcbd53b7d8` · [字段定义](../../DATASET.md)*
