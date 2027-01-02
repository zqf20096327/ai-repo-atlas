# conahmorgan2304/sentient

⭐ 63 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**给 Home Assistant 全屋语音助手加上共享记忆与家庭规则的 AI 大脑**

作为 Home Assistant 的自定义集成（HACS 安装），为家中所有语音助手与自动化提供单一共享的'家庭大脑'：跨房间的记忆存储（事实/偏好/惯例/纠正分类管理）、按人所在位置与时段调度的广播、提醒/监视/后续跟进、简报、设备历史记录与文档问答。关键机制是简单指令不调用 AI 直接执行、回答前自检工具实际结果、标注设备先询问再动作；大量功能默认关闭需手动开启，复用 Home Assistant 已有的 AI 而无需额外账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 所有语音助手共享一份记忆与家庭规则，记忆可读取、搜索、编辑、固定或遗忘
- 回答前自检：未实际执行的工具动作不会被报为'Done'，无响应设备如实报告
- 简单指令（开关灯、音量等）即时执行，不调用 AI
- 标注设备动作前先询问，Never touch 列表完全排除

## 适用场景

- 全屋多个语音助手共用同一份家庭记忆与规则
- 让广播只出现在有人所在的房间并遵守安静时段
- 用自然语言查询家中设备历史和说明书文档

## 场景标签

`语音 Agent` `文档问答` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: There is one brain, shared by every voice assistant and automation in the house. It uses the AI you already have in 
> L21: Sentient works inside Home Assistant's own voice assistants. Tick it for a conversation agent and that agent gets t

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 47 --> 64
    line [48, 49, 53, 54, 63, 63]
```

2026-12-04 48 → 2027-01-02 63（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1adcebea4d10` · [字段定义](../../DATASET.md)*
