# conahmorgan2304/sentient

⭐ 54 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 提供跨语音助手共享记忆与家庭规则的组件**

作为 Home Assistant 自定义组件运行，为家中所有语音助手与自动化提供单一的共享记忆、房屋规则与统一播报通道。简单指令（开关设备、调节音量）以规则直接执行、不调用 AI；复杂问题交给 Home Assistant 已有的对话 agent，并在回复前核验工具是否真的执行。记忆按事实/偏好/例程/纠正分类，可编辑与遗忘。多数扩展功能默认关闭，由用户逐项开启。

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

- 一个共享大脑供所有语音助手与自动化使用，复用 Home Assistant 已有 AI，无需额外账号或 API key
- 回复前自检：比对 AI 回答与实际发生的设备动作
- 记忆分类存储（事实/偏好/人物/例程/纠正），支持钉选、搜索、编辑与遗忘
- 统一播报通道管理房间定位、安静时段、音量与防重复

## 适用场景

- 在多个房间的语音助手间共享记忆与上下文继续对话
- 让提醒播报到有人所在的房间并避开安静时段
- 用自然句子添加房屋规则并让 AI 在操作特定设备前先询问

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The household brain for Home Assistant: it remembers, speaks in the right room, notices what's going on and learns
> L7: There is one brain, shared by every voice assistant and automation in the house. It uses the AI you already have in 
> L21: Sentient works inside Home Assistant's own voice assistants. Tick it for a conversation agent and that agent gets t

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 46 --> 55
    line [47, 48, 49, 53, 54, 54]
```

2026-12-02 47 → 2026-12-31 54（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d21689e7fa25` · [字段定义](../../DATASET.md)*
