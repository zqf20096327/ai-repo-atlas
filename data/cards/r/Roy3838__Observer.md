# Roy3838/Observer

⭐ 1,828 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Roy3838/Observer) · [官网](https://observer-ai.com/) · 个人维护

**让 AI 代理免等待监控屏幕任务的本地微代理框架**

Observer 是一个运行在本地模型上的微代理框架，通过小决策模型每 10 秒检查屏幕指定区域，状态变化时唤醒外部代理，避免代理空耗 token 等待。提供桌面应用（macOS/Windows/Linux，内置 llama.cpp）、浏览器 Web 应用与 MCP 服务器三种形态；微代理按 Sensors → Model → Code 循环运行，支持截图/摄像头/剪贴板/麦克风等传感器、通知工具（Discord/Telegram/邮件/短信等）与决策模型（yes/no 概率、JSON 多问题）。自托管 Docker 方案已标记弃用。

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

- MCP 服务器接入 Claude Code、OpenCode、Codex 等任意 MCP 客户端
- 本地决策模型每 10 秒检查屏幕区域，唤醒等待中的代理
- 桌面应用内置 llama.cpp，可运行 GGUF+mmproj 模型，也支持 OpenAI 兼容端点
- Sensors → Model → Code 循环的微代理框架，含 8 类传感器与通知/录像工具

## 适用场景

- 训练或仿真跑完/崩溃时自动唤醒代理去处理并通知我
- 监控应用新 UI 上线自动截图发到 Slack
- 用摄像头传感器判断房间是否有人并触发通知

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: It works with Claude Code, OpenCode, Codex, OpenClaw, Hermes or any MCP client.
> L60: 2. A small local decision model checks that box every 10 seconds.
> L75: Each micro-agent runs in a loop: **Sensors → Model → Code**.

## 星数曲线

```mermaid
xychart-beta
    title "Roy3838/Observer 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 1807 --> 1828
    line [1808, 1811, 1813, 1815, 1814, 1819, 1818, 1819, 1822, 1823, 1825, 1826, 1827, 1827]
```

2026-11-17 1,808 → 2026-12-16 1,827（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ebccb2c9f556` · [字段定义](../../DATASET.md)*
