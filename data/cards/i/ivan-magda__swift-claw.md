# ivan-magda/swift-claw

⭐ 18 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ivan-magda/swift-claw) · [官网](https://swift-claw.ivanmagda.dev) · 个人维护

**自托管单二进制 Swift 个人 AI 助手，经 Telegram 交互**

以单个纯 Swift 守护进程（clawd）运行的个人 AI 助手，配套 Telegram 机器人，接入用户自选的 LLM 端点。提供持久记忆（SQLite 与 Markdown 文件）、定时与主动任务、从反馈中学习的任务机制、MCP 服务器工具接入、SKILL.md 技能文件、语音转写与照片识别、一次性 VM 沙箱代码执行。安全机制包括 Telegram ID 白名单、AES-GCM 密文保存、工具调用审批卡与提示注入遏制。面向想在自有硬件上自托管助手的个人用户，支持 macOS arm64 与 Linux x86_64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制守护进程，状态存于自有机器的 SQLite、加密密文与 Markdown
- 工具调用需 Telegram 审批，入站内容仅作数据处理
- 支持任意 OpenAI 兼容端点，亦可经 ChatGPT 订阅运行模型
- MCP 服务器工具接入与 SKILL.md 自定义技能

## 适用场景

- 在自有硬件上运行常驻个人助手并经 Telegram 对话
- 从聊天审批并委派编码任务，回收 pull request 结果卡
- 配置定时任务、跨会话日记与持久记忆

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **Your always-on personal AI assistant. One pure-Swift daemon on hardware you own.**
> L15: `clawd` pairs a private Telegram bot with the LLM of your choice. It remembers what you
> L51: - **Bring your own model.** Any OpenAI-compatible endpoint works, and `clawd auth login`

## 星数曲线

```mermaid
xychart-beta
    title "ivan-magda/swift-claw 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-15", "2026-12-26"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-27 16 → 2026-12-26 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `874def2a7f7f` · [字段定义](../../DATASET.md)*
