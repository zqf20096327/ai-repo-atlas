# conahmorgan2304/sentient

⭐ 48 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 语音助手提供共享记忆与家庭规则**

一个 Home Assistant 自定义集成：为已配置的 Assist 语音代理提供跨代理共享的记忆库、按房间定位的播报规则（静音时段、去重、排队）以及基于设备历史的学习建议。功能涵盖时间线记录、提醒与例程、Telegram 问答、摄像头事件观察等，每项功能均可在设置中独立开关。使用 Home Assistant 中已配置的 AI 提供商，无需单独账号或 API key，要求 HA 2025.10 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个 Assist 代理共享同一记忆库，可在侧边栏审阅、编辑或遗忘
- 播报按房间活动定位、遵守静音时段、去重并排队等待
- 学习模块在选定设备历史中寻找模式并给出可采纳的例程建议
- Mind 页面与 What leaves the house 展示已学内容与出站 AI 请求

## 适用场景

- 让全屋多个语音助手共享家庭事实与偏好
- 在所在房间的音箱播报提醒而不打扰全家
- 用 Telegram 按钮回答设备提问或私聊助手
- 回顾外出期间家中发生的变化并询问原因

## 场景标签

`语音 Agent` `Agent 记忆` `知识库管理` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: Assist agents with Sentient enabled share the same memories and tools, and automations can use the same speech rule
> L77: **Requirements.** Home Assistant **2025.10 or newer**. For voice, configure a compatible Home Assistant conversatio
> L79: 1. On **2026.11 or newer**, open **Settings → Marketplace** and install **Sentient**. On **2025.10–2026.10**, searc

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 52
    line [6, 36, 37, 40, 42, 43, 45, 46, 47, 48, 48]
```

2026-11-06 6 → 2026-12-06 48（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1bdebb9fa666` · [字段定义](../../DATASET.md)*
