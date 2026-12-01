# conahmorgan2304/sentient

⭐ 47 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 语音助手提供共享记忆与家居规则的组件**

一个 Home Assistant 自定义集成，为多个 Assist 语音代理提供共享家庭记忆、公告路由、提醒/例行程序、时间线记录与摄像头问答等能力。通过用户在 Home Assistant 中已配置的 AI 提供方运行，无需单独账号或 API key。支持设置向导、Setup doctor 配置检查、访客模式与敏感操作的强制确认机制。经 Marketplace 或 HACS 安装，要求 Home Assistant 2025.10 或更新版本。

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

- 跨多个 Assist 代理共享家庭记忆并可用侧边栏审阅/编辑/遗忘
- 按房间活动选择音箱播报、支持静音时段与去重
- 可选学习功能从设备历史中识别重复模式并提出例行程序
- 提供 guarded 机制对敏感设备操作要求单独确认

## 适用场景

- 让家里不同房间的语音助手共享同一份家务记忆和提醒
- 自动化公告按房间活动路由到合适的音箱并避开静音时段
- 询问摄像头当前画面或设置基于传感器事件的监视
- 在自动化中调用 sentient.say 等服务发送播报与提醒

## 场景标签

`语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Assist agents with Sentient enabled can share household memories and use its tools. Automations can use the same spe
> L61: **Requirements.** Home Assistant **2025.10 or newer**. For voice, configure a compatible Home Assistant conversatio

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-01"]
    y-axis "stars" 2 --> 51
    line [8, 27, 31, 34, 6, 36, 37, 40, 42, 43, 45, 46, 47, 47]
```

2026-10-29 8 → 2026-12-01 47（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7b66163abd78` · [字段定义](../../DATASET.md)*
