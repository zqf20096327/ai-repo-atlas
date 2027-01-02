# kirandas-me/squaddive

⭐ 22 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kirandas-me/squaddive) · [官网](https://squaddive.com) · 个人维护

**macOS 上多 AI agent 并行操作应用的桌面工具**

开源原生 Swift 应用，让用户组建多个 AI agent 在自己的应用窗口中并行工作，每个 agent 拥有独立标注光标与键盘输入。通过语音（按住 Right Option 或 Live mode）、命令栏、拖放、手机消息或 webhook 下达指令；路由层用代码（非模型）分发任务。安全机制包括代码级步骤门控、undo 日志、审计日志与花费限额。支持 Claude/OpenAI/Gemini/OpenRouter 密钥或 Ollama/LM Studio 本地模型。需 macOS 14+ 且 Apple silicon，应用尚未经 Apple Developer ID 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 有独立光标与键盘，按窗口 ID 定位操作
- 按成本排序的操作层级：shell→AppleScript→辅助功能树→菜单→浏览器→截图
- Watch and learn 一次性录制重复任务，重放无需模型调用
- Heartbeat/Schedules/Goals 提供定时与目标驱动的自主运行

## 适用场景

- 让多个 agent 同时在不同应用里处理文件、表格和网页
- 用语音指挥 Mac 完成日常重复任务
- 设置定时任务让 agent 定期汇报或提醒

## 场景标签

`GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Open-source AI agents for macOS.
> L25: Tell your Mac what you need. Create a team of AI agents that work in parallel across your apps, each with its own l
> L28: It's a native Swift app, free and open source, and it runs on **the model you choose**: Claude, OpenAI, Gemini or O

## 星数曲线

```mermaid
xychart-beta
    title "kirandas-me/squaddive 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 23
    line [5, 19, 22, 22]
```

2026-12-30 5 → 2027-01-02 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ec971e1ea65c` · [字段定义](../../DATASET.md)*
