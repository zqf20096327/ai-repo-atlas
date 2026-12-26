# conahmorgan2304/sentient

⭐ 53 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**Home Assistant 的共享家庭记忆与语音规则中枢组件**

Home Assistant 自定义组件，为家中所有语音助手和自动化提供单一共享记忆、房规与播报通道。机制上：简单命令（开关灯、音量）用规则直接执行不调用 AI，复杂问题才交给 HA 已接入的对话 agent；回复播出前对照实际设备状态核验，支持纠正指令、跨房间延续对话、按标签设备先确认再操作。功能覆盖提醒、监控、简报、文档问答、房间在场检测与暖气控制，多数功能默认关闭需手动开启。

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

- 一个大脑供所有语音助手共享，使用 HA 已有 AI 无需额外账号或 API key
- 回复播出前自检：与实际设备状态比对，未执行的事不报 Done
- 记忆分类型存储，可读改删，夜间自动去重与合并矛盾项
- 统一播报通道：按占用房间定向、静音时段、防打扰去重

## 适用场景

- 给全屋语音助手装上共享记忆和家庭规则
- 用自然语言查询门窗、暖气、设备历史
- 管理全屋播报避免多个自动化互相抢话
- 让各房间的提醒和简报说给该听的人

## 场景标签

`语音 Agent` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: There is one brain, shared by every voice assistant and automation in the house. It uses the AI you already have in 
> L21: Sentient works inside Home Assistant's own voice assistants. Tick it for a conversation agent and that agent gets t

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 44 --> 54
    line [45, 46, 47, 48, 49, 53, 53]
```

2026-11-27 45 → 2026-12-26 53（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b4a0fc3663b2` · [字段定义](../../DATASET.md)*
