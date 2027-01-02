# conahmorgan2304/sentient

⭐ 68 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 全屋语音助手提供共享记忆与家务规则的组件**

Home Assistant 自定义组件（HACS 安装），为家中所有语音助手与自动化提供单一的共享大脑：跨房间记忆（事实/偏好/例行/纠正分类管理）、按人在哪个房间播报、安静时段与音量管理、提醒/监视/后续跟进、晨间简报、历史问答与文档查询。简单指令不调用 AI 直接执行，AI 仅在需要时介入；用户可逐项开关高级功能，可限制 AI 触碰的设备。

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

- 所有语音助手共享一份记忆与房屋规则，无需额外账号或 API key
- 简单指令（开关灯、音量）不经 AI 调用即时执行
- 回答前自检：工具未实际执行则不说 Done
- 记忆可读取/搜索/编辑/置顶/遗忘，夜间自动合并重复与矛盾

## 适用场景

- 多品牌音箱共存的家中统一语音问答入口
- 让提醒播报到当前所在房间而非全屋
- 出门回家后听取错过事项的简报
- 用自然语言查询家中设备历史与说明书文档

## 场景标签

`语音 Agent` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: Home Assistant knows what every device is doing. Sentient adds what usually sits between them: memory, judgement and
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `560db1c23eef` · [字段定义](../../DATASET.md)*
