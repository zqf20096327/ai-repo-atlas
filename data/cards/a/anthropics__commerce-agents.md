# anthropics/commerce-agents

⭐ 3,620 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/anthropics/commerce-agents) · [官网](https://claude.com/solutions/commerce) · 组织维护

**基于 Claude 构建购物与商户 agent 的参考蓝图**

提供两个可运行的商业 agent 参考实现：面向顾客的购物 agent（搜索、比价、填购物车、订单与政策问答、记忆）和面向运营人员的商户 agent（分析解读、上架维护、库存与订单告警、定价促销、草拟活动）。每个 agent 以 prompt、skills、tool contracts、gates 定义一次，可在 Messages API、Claude Agent SDK 和 Managed Agents 三种路径运行。附四个垂直行业示例（零售/旅行/电信/娱乐），所有写入均为暂存待人工审批，示例不做真实下单与扣款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 购物与商户两个 agent，各含五个技能流（skills）
- 三种运行路径：Messages API、Agent SDK、Managed Agents
- 内建安全机制：fencing、来源门控、上限、记忆校验、商户审批门
- 四个垂直行业示例与 Claude Code 脚手架插件

## 适用场景

- 在自己的应用中嵌入购物助手
- 为运营团队搭建商户后台 agent
- 参考蓝图为自有业务系统搭建议价、库存、结账等 agent 流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Two commerce agents built on Claude: a **shopping agent** a business embeds in its app for
> L5: once (prompt, skills, tool contracts, gates) and runs on the Messages API, the Claude Agent
> L37: The Claude Code plugin scaffolds an agent on these packages against your systems, or reviews

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/commerce-agents 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3491 --> 3631
    line [3502, 3510, 3530, 3535, 3541, 3543, 3546, 3547, 3560, 3565, 3570, 3573, 3574, 3581, 3586, 3589, 3588, 3589, 3591, 3594, 3598, 3602, 3606, 3612, 3614, 3619, 3620]
```

2026-11-24 3,502 → 2026-12-23 3,620（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `dd40800e0ee8` · [字段定义](../../DATASET.md)*
