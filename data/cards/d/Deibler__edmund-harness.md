# Deibler/edmund-harness

⭐ 24 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Deibler/edmund-harness) · 个人维护

**macOS 个人助理守护进程：让亲友经 iMessage 与你的 Claude Code 对话**

将 Claude Code 或 Codex CLI 包装为可经 iMessage 收发消息的个人助理守护进程：每段对话拥有独立模型线程、记忆与工作目录，可回复私聊与群聊、从故障中恢复，并允许主动发起消息。记忆层按人维护 markdown 文件，含观察累积、规则整合与搜索索引；发送依赖注入 Messages.app 的 dylib，需禁用 SIP。对话运行于现有 Claude Code/Codex 订阅，无需对话用 API key。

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

- 每人独立记忆文件：观察累积、规则整合、搜索归档
- 六个确定性门控的经济化主动消息机制（冷却、周上限、强度设置）
- 发送后核验消息落入目标会话，失败分类恢复
- 29 个按需读取的技能，模型可自写并经同意发布

## 适用场景

- 让家人朋友通过 iMessage 与一个了解他们沟通习惯的助理对话
- 家庭场景中按人头计费的多媒体生成（OpenRouter + Stripe）
- 通过 Twilio 通道同时支持短信回复与退订合规

## 场景标签

`Agent 记忆` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L6: edmund-harness is a macOS daemon that turns Claude Code or Codex CLI into
> L8: thread, its own memory, and its own working directory. It replies to DMs and
> L22: It reaches people through iMessage because that is what everyone in the house

## 星数曲线

```mermaid
xychart-beta
    title "Deibler/edmund-harness 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b32565223435` · [字段定义](../../DATASET.md)*
