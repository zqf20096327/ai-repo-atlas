# bieniu/ha-perplexity

⭐ 33 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bieniu/ha-perplexity) · 个人维护

**Home Assistant 的 Perplexity 对话代理与 AI 任务集成**

为 Home Assistant 提供 Perplexity 接入的自定义集成，通过 Home Assistant Marketplace 或手动安装，配置时填入 Perplexity API key。支持三种用法：作为语音助手的 conversation agent（beta）、AI Task 平台生成文本内容、AI Task 评估（ai_task.evaluate，基于 Perplexity Decisions API 返回 yes/no、选择、打分及概率，可附 PNG/JPEG/WebP 图像）。提供 Fast/Low/Medium/High 四种 Agent API 预设、可调 reasoning effort、通过 Assist API 控制暴露实体、GetLiveContext 实时状态查询、定时器与延迟指令，以及默认关闭的 token 用量诊断传感器。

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

- conversation agent、AI Task、AI Task 评估三种平台接入
- Decisions API 返回 yes/no/选择/打分及概率，支持图像附件
- Fast/Low/Medium/High 四种 Agent API 预设与 reasoning effort 配置
- 每个 agent/任务的 token 用量诊断传感器（默认关闭）

## 适用场景

- 把 Home Assistant 语音助手的对话代理切换为 Perplexity
- 用 AI Task 生成天气描述等文本或从摄像头快照计数物体
- 用 Decisions API 做是否发通知等自动化决策
- 通过 token 用量传感器统计各 agent 的用量

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Perplexity integration for Home Assistant.
> L29: Now you can add Perplexity conversation agent, AI task or AI task evaluation configuration.
> L33: To configure Perplexity as a conversation agent for you Voice assistant:

## 星数曲线

```mermaid
xychart-beta
    title "bieniu/ha-perplexity 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-04 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a8fa9a22ec40` · [字段定义](../../DATASET.md)*
