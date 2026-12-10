# bieniu/ha-perplexity

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/bieniu/ha-perplexity) · 个人维护

**Home Assistant 的 Perplexity 对话代理与 AI 任务集成**

为 Home Assistant 提供 Perplexity 集成：可将其配置为语音助手的对话代理，支持 Fast/Low/Medium/High 四种预设与可选推理强度配置；提供 AI Task 平台用于界面内的 AI 建议，以及基于 Perplexity Decisions API 的 ai_task.evaluate，用概率回答是非/选择/评分问题并支持图像附件评估；可控制暴露给 Assist 的实体并通过 GetLiveContext 工具读取实时实体状态，支持带计时器的延迟指令。安装来自 Home Assistant Marketplace 或手动安装，需在 Perplexity 账户页生成 API key。因 Perplexity 停用 Sonar 模型，集成已迁移到 Agent API 并自动迁移旧配置条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 作为 Home Assistant 语音助手的 Perplexity 对话代理（beta）
- AI task evaluation 经 Decisions API 输出概率型答案，支持 PNG/JPEG/WebP 图像附件
- 四种 Agent API 预设（Fast/Low/Medium/High）与可配置推理强度
- 通过 Assist API 的 LLM 工具控制实体暴露并经 GetLiveContext 获取实时状态

## 适用场景

- 用 Perplexity 作为 Home Assistant 的语音对话代理
- 让 AI 根据相机快照统计车辆数量并生成天气描述
- 让 AI 依据概率判断是否发送通知

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Perplexity integration for Home Assistant.
> L52: Perplexity integration supports:
> L54: - Conversation platform (beta)

## 星数曲线

```mermaid
xychart-beta
    title "bieniu/ha-perplexity 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-20", "2026-12-10"]
    y-axis "stars" 32 --> 35
    line [34, 33, 33]
```

2026-11-11 34 → 2026-12-10 33（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `56d26a910b48` · [字段定义](../../DATASET.md)*
