# ArjunFrancis/openhr-agent

⭐ 10 · JavaScript · 推送 2026-02-23 · [GitHub](https://github.com/ArjunFrancis/openhr-agent) · 个人维护

**自主求职/接单 AI 代理：替自由职业者发现机会并自动投递**

一个以 CLI 形式安装运行的自主代理，围绕个人职业变现提供十余个命令：从 GitHub/LinkedIn 抓取并分析技能、在 Upwork/Indeed 等平台检索机会、生成提案并按三级审批模式自动投递，另含费率优化、客户风险预测、面试成功率预测、薪资谈判辅助、联合创始人匹配与被动收入扫描等模块。运行依赖 Node.js 18+ 与 PostgreSQL 14+，AI 功能需 Anthropic API key，数据声明为本地优先存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 提案生成（Claude Sonnet 4），含三种语气变体与 1-10 自动评分
- 三级审批的自动投递引擎：逐条审核/低额自动/完全自动
- 技能发现：分析 GitHub 代码、LinkedIn 经历与内容输出
- 费率优化、客户风险预测、面试成功率预测等决策辅助命令

## 适用场景

- 让代理 24/7 在多个自由职业与招聘平台搜寻机会并代为申请
- 依据个人技能数据获得报价与薪资谈判建议
- 从代码和社交内容中发现可变现的技能并补齐差距
- 按技能匹配联合创始人或被动收入渠道

## 场景标签

`AI 助手` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L203: ### Proposal Generation (Claude Sonnet 4)
> L209: ### Auto-Apply Engine
> L307: - **Language:** JavaScript (Node.js)

## 星数曲线

```mermaid
xychart-beta
    title "ArjunFrancis/openhr-agent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1120b92f9be5` · [字段定义](../../DATASET.md)*
