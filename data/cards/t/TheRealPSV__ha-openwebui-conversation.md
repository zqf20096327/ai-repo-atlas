# TheRealPSV/ha-openwebui-conversation

⭐ 55 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/TheRealPSV/ha-openwebui-conversation) · 个人维护

**Home Assistant 的 OpenWebUI 对话代理集成，支持网络搜索**

面向 Home Assistant 用户的社区集成：将 OpenWebUI 服务接入为对话代理（Conversation Agent），可用于自动化流程；并提供 AI Task 实体生成自由文本或结构化数据（如自动化命名建议），支持视觉模型的图像附件。通过 OpenWebUI 的 Web Search 能力与可配置的触发语句执行网络搜索并汇总结果。限制：不能控制家居设备、不能作为句子触发器；不支持图像生成与 evaluate 实体；建议使用 OpenWebUI 中克隆的模型而非基础模型。通过 HACS 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 OpenWebUI 接入 Home Assistant 作为对话代理与 AI Task 实体
- 基于可配置触发语句的网络搜索并模型汇总
- 支持通过认证代理所需的附加 HTTP 头
- 模型列表自动从 OpenWebUI 克隆模型中读取

## 适用场景

- 在 Home Assistant 自动化中调用 LLM 生成文本或结构化数据
- 让语音助手按触发语句搜索网络并播报摘要
- 为保存自动化时生成名称与描述建议

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: The OpenWebUI integration adds a conversation agent powered by [OpenWebUI][openwebui] in Home Assistant.
> L19: This integration also creates an **AI Task** entity that can generate free text or structured data through OpenWebU
> L107: Options related to performing a web search with OpenWebUI. The agent will perform a web search through OpenWebUI a

## 星数曲线

```mermaid
xychart-beta
    title "TheRealPSV/ha-openwebui-conversation 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55, 55]
```

2026-12-03 51 → 2027-01-01 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e44efc022239` · [字段定义](../../DATASET.md)*
