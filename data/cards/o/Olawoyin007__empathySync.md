# Olawoyin007/empathySync

⭐ 16 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Olawoyin007/empathySync) · 个人维护

**本地运行的 AI 助手：办完事就劝你离开，克制过度纠缠**

通过 Ollama 在本地运行的 AI 助手，无账号、无云端、无遥测，对话默认不存储。对邮件、代码、解释、规划等日常任务正常作答；对情绪困扰、健康、金钱、危机等话题触发代码层（非系统提示词）的限制机制：回复变短、移除挽留性追问、指向用户指定的信任联系人或真实服务，危机措辞直接返回 13 国求助热线且不经过模型。README 附 490 条对抗提示与 216 条实际任务的自测基准，含失败类别分解与已知缺口清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 消息处理代码层强制克制规则，不依赖可被绕过的系统提示词
- 危机措辞硬停并返回 13 国求助热线，不达模型
- 490 条对抗提示自测：模型单独 40% vs 管道 72% 克制率，附复现命令
- 响应文案存于 YAML，非开发者可不经改代码提交措辞修正

## 适用场景

- 想要不依赖 API key 和订阅的本地私人助手
- 研究结构化克制的参考实现，管道可嵌入且 ConversationSession 支持无头运行
- 心理咨询师与领域专家审校应答措辞

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: A local AI assistant that helps you finish what you came for and then gets out of the way.
> L24: Everything runs on your machine through Ollama, with no accounts, no cloud and no telemetry. Conversations are neve

## 星数曲线

```mermaid
xychart-beta
    title "Olawoyin007/empathySync 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0abd92cf377b` · [字段定义](../../DATASET.md)*
