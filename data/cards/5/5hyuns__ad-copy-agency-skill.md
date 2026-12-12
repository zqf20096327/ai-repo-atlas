# 5hyuns/ad-copy-agency-skill

⭐ 10 · Python · MIT · 推送 2026-10-08 · [GitHub](https://github.com/5hyuns/ad-copy-agency-skill) · [官网](https://5hyuns.github.io/ad-copy-agency-skill/) · 个人维护

**用广告公司多角色流程生成广告标题的 Claude Code 技能**

开源 Claude Code 插件（技能名 copy-masters），以广告代理公司工作流生成广告标题：策划重构 brief、创意总监多轮评审、三个创意团队各写 33 条、客户按事实与广告法规（US FTC/KR）检查后定稿，输出最终标题、两条备选、每条标题的流转路径与流程检查表。同一语言市场输出英文或韩文文案。需要 Claude Code 与 Python 3 标准库；README 自述与单一精心编写的 prompt 相比胜率约 0.37，仅产出标题，不含视觉与正文。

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

- 每角色一个 agent 的多角色工作流：策划、CD、三团队、客户评审
- 团队不选自己文案、CD 匿名评审的隔离与评审机制
- 客户步骤做事实与广告法规检查，未验证内容标记 [client to confirm]
- 输出每条文案的流转路径与流程检查表，同品牌学习日志复用

## 适用场景

- 为社交信息流、搜索广告、落地页或视频脚本生成标题
- 要求文案中的产品数字与用户引言有出处、经事实核查
- 在美/韩市场按当地频道规范与广告法规检查文案

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source Claude Code plugin for AI ad copywriting. It writes advertising headlines by running a real ad agency
> L7: Ads are rarely one person writing one good sentence. A planner reframes the brief, a creative director reviews it, s

## 星数曲线

```mermaid
xychart-beta
    title "5hyuns/ad-copy-agency-skill 星数(近 8 点)"
    x-axis ["2026-10-22", "2026-10-23", "2026-10-24", "2026-10-28", "2026-11-06", "2026-11-08", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 8, 9, 10, 10]
```

2026-10-22 6 → 2026-12-12 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `77b87a213ff6` · [字段定义](../../DATASET.md)*
