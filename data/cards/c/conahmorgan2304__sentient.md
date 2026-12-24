# conahmorgan2304/sentient

⭐ 49 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**给 Home Assistant 语音助手加共享记忆与家务规则的组件**

Home Assistant 自定义集成：为多个 Assist 语音代理提供共享记忆（可查看、编辑、遗忘的家务事实与偏好）、按所在房间播报与静音时段等发言规则，并监视选定传感器读数，从设备历史中识别可采纳的例程建议。使用 Home Assistant 中已配置的 AI 提供商，无需单独账号或 API key；每项功能均有独立开关。需 Home Assistant 2025.10+，语音与摄像头分析需已配置的对话代理与 AI Task 实体。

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

- 多个 Assist 代理共享同一份记忆与工具
- 按房间活动选择播报位置，支持静音时段与去重
- 从选定设备历史中学习例程并以建议形式供采纳
- 通过 Marketplace/HACS 安装，含设置向导与 Setup doctor 自检

## 适用场景

- 让家里所有语音助手共享同一套记忆和家务规则
- 提醒只在当前所在房间播报而不打扰全屋
- 从摄像头画面提问并结合 Frigate 事件建立监视

## 场景标签

`语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The household brain for Home Assistant: it remembers, speaks in the right room and notices what's going on.**
> L13: Assist agents with Sentient enabled share the same memories and tools, and automations can use the same speech rule
> L77: **Requirements.** Home Assistant **2025.10 or newer**. For voice, configure a compatible Home Assistant conversatio

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-24"]
    y-axis "stars" 42 --> 50
    line [43, 45, 46, 47, 48, 49]
```

2026-11-25 43 → 2026-12-24 49（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9ca4db6e24fa` · [字段定义](../../DATASET.md)*
