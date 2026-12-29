# SamarthY06/OpenValet

⭐ 17 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SamarthY06/OpenValet) · 个人维护

**用自己的 Claude 登录在 Mac 上运行的语音/WhatsApp 智能助手**

OpenValet 是一个开源的 macOS 语音助手：唤醒词、语音识别、结束检测和语音合成本地运行，推理大脑通过 Claude Agent SDK 使用用户自己的 Claude Code 登录。可跨 Chrome、Mail、WhatsApp、Notes、日历等应用执行任务，支持在 WhatsApp 群组回复、定时自主任务、屏幕查看、画板讲解，规则式安全门在不可逆操作前要求口头确认。目前仅支持 Apple Silicon 的 macOS 14+，通过安装脚本部署为菜单栏应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唤醒词、语音识别、语音合成本地运行，音频不出本机
- 通过 Claude Agent SDK 使用用户自己的 Claude 登录
- 规则式安全门拦截发送/删除等不可逆操作，需口头确认
- 本地记忆文件 memory.md 可读，闲置约 1% CPU

## 适用场景

- 用语音跨应用完成检索、记笔记、发消息等任务
- 在 WhatsApp 群里用自己的消息触发助手回答
- 设置定时自主任务并让它完成后汇报

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Code agent loop through the Claude Agent SDK) with your own Claude login; the wake word, speech
> L44: - **Works across your apps**: Chrome (your own logged-in browser), Mail, WhatsApp, Notes, Calendar, Reminders, Find

## 星数曲线

```mermaid
xychart-beta
    title "SamarthY06/OpenValet 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 18
    line [10, 16, 17, 17]
```

2026-11-30 10 → 2026-12-29 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39a5ad59cda4` · [字段定义](../../DATASET.md)*
