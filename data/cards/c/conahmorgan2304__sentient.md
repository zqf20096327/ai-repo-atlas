# conahmorgan2304/sentient

⭐ 48 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 多语音助手提供共享记忆与居家感知的组件**

Home Assistant 自定义集成，为多个 Assist 语音代理提供共享记忆、居家公告规则与学习功能：记忆可在侧边栏审查编辑，公告按所在房间送达并遵守静音时段与去重，支持 Telegram 与 Companion app 送达，可选学习例程并从设备历史中发现规律。使用用户在 Home Assistant 已配置的 AI provider，无需单独账号或 API key，每个功能独立开关。要求 Home Assistant 2025.10+，语音需兼容的 conversation agent，相机分析需 AI Task entity。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Assist 代理共享记忆，可在侧边栏审查、编辑或遗忘
- 公告按房间送达，遵守静音时段、去重与排队规则
- 从设备历史学习模式并主动提供例程建议供采纳
- Mind 页与 What leaves the house 展示学习内容与外发 AI 请求

## 适用场景

- 多个语音助手共享同一份家庭记忆与规则
- 让提醒只在你所在的房间播报
- 用 Telegram 按钮确认 Sentient 的提问
- 从门、窗、加热等读数中发现异常与例程

## 场景标签

 · 领域:智能家居

## 证据(README 行号)

> L3: **The household brain for Home Assistant: it remembers, speaks in the right room and notices what's going on.**
> L13: Assist agents with Sentient enabled share the same memories and tools, and automations can use the same speech rule

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-22"]
    y-axis "stars" 42 --> 49
    line [43, 45, 46, 47, 48, 48]
```

2026-11-23 43 → 2026-12-22 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `89a5bed85490` · [字段定义](../../DATASET.md)*
