# di37/system-design-skills

⭐ 10 · Markdown · 推送 2026-12-13 · [GitHub](https://github.com/di37/system-design-skills) · 个人维护

**给 Claude 用户做后端架构设计/评审/质询的两个技能包**

面向 Claude Code 的两个系统设计技能：large-scale-system-design 覆盖从起步到数百万用户规模的扩容路径（容量估算、副本与分片、缓存与热点键、事件流、视频管线与 CDN、多区域容灾），ai-saas-system-design 面向小团队 AI 产品的架构（模型调用网关、流式响应、RAG、计量计费、队列与连接池）。每个技能含设计/诊断/评审/质询/决策五种模式，Challenge 模式逐组件给出保留或裁撤的判断及算术依据。安装方式为将技能文件夹复制到 Claude skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能各含 design/diagnose/review/challenge/decide 五种模式，大规格技能另加估算与面试演练模式
- Challenge 模式逐组件输出假设、判定（keep/cut/defer/replace）与可推翻判定的测量指标
- 技能目录含 SKILL.md 工作流、references 主题文件与 evals 测试用例
- 覆盖大规模系统与 AI SaaS（模型网关、RAG、计量计费）两类架构主题

## 适用场景

- 为从零增长到大规模用户的应用设计后端架构
- 架构评审时质询缓存、队列等组件是否真的必要
- 解答容量估算类系统设计面试题
- 为小团队 AI 产品设计模型网关与 RAG 基础设施

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L12: Two Claude skills for designing, reviewing and troubleshooting backend architecture. Both start from one question (
> L89: Copy a skill folder into your Claude skills directory, for example:

## 星数曲线

```mermaid
xychart-beta
    title "di37/system-design-skills 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-13", "2026-12-14", "2026-12-26"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-07 7 → 2026-12-26 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4878475dc280` · [字段定义](../../DATASET.md)*
