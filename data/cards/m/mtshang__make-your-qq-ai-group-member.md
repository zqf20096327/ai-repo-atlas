# mtshang/make-your-qq-ai-group-member

⭐ 35 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/mtshang/make-your-qq-ai-group-member) · 个人维护 · 中文 README

**把 QQ 小号部署成 AI 群友的一键部署 Skill**

这是一个 Agent Skill（部署编排包），交给支持 Skill 的 AI Agent（WorkBuddy、Claude Code 等）后，Agent 按 SKILL.md 流程自动完成 QQ AI 群聊机器人的部署：拼装 AstrBot（LLM 管家）+ NapCatQQ（QQ 协议端）+ 读空气插件，含下载、配置、启动、扫码引导与七项验收，全程不改上游代码。用户只需提供 QQ 小号与大模型 API key。注意：2026 年 11 月起 NapCatQQ 删库，新部署已无法完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 按 SKILL.md 全自动完成下载/配置/插件安装/启动/验收
- 读空气：不 @ 也可按概率自然接话，带情绪/注意力/疲劳机制
- 识图吐槽（依赖视觉模型）、预置可替换人格卡
- 不修改上游代码，仅做部署编排，含 32 条踩坑记录

## 适用场景

- 给自己的 QQ 群加一个有人设的 AI 群友
- 让 AI Agent 代办 QQ 机器人全套部署配置
- 学习 AstrBot + NapCatQQ 的拼装与踩坑经验

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: > 把一个 QQ 小号变成有"人设"、会读空气的 AI 群友。全组件免费开源。
> L11: 这是一个 **Agent Skill**（智能体技能包）：把它喂给任意支持 Skill 的 AI Agent（WorkBuddy、Claude Code 等），Agent 会按 `SKILL.md` 里的流程自动完成全部部署——下
> L39: - 🧩 **拼装开源组件**：AstrBot（LLM 管家）+ NapCatQQ（QQ 协议端）+ astrbot_plugin_group_chat_plus（读空气插件），本 skill 不修改任何上游代码，只做部署编排

## 星数曲线

```mermaid
xychart-beta
    title "mtshang/make-your-qq-ai-group-member 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-21", "2026-12-23"]
    y-axis "stars" 34 --> 38
    line [37, 36, 35, 35]
```

2026-11-24 37 → 2026-12-23 35（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4ca8414a5042` · [字段定义](../../DATASET.md)*
