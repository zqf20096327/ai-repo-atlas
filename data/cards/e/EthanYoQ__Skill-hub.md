# EthanYoQ/Skill-hub

⭐ 13 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/EthanYoQ/Skill-hub) · 个人维护 · 中文 README

**面向 Codex/Claude Code 等 Agent 的中文技能库（59 个 SKILL.md）**

Skill-hub 收集 59 个可复用的 SKILL.md Agent 技能，按 7 个能力域（Agent 工程、编程语言、框架、数据检索、媒体内容、写作营销、行业业务）组织，提供按名称、能力域浏览的索引与机器可读 skills-lock.json。仓库含来源索引记录已验证上游及升级策略，提供 git clone 本地接入、Directory Junction 多 Agent 共享技能目录、同步与索引重建 PowerShell 脚本，以及每周自动执行的上游比对工作流。所有技能入库前须脱敏，采用 MIT License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个技能按 7 个能力域组织，提供名称/能力域/机器可读三种索引
- 来源索引 skill-upstreams.json 记录上游验证状态与升级策略
- git clone 本地接入，Directory Junction 脚本让多个 Agent 共享技能目录
- 每周自动执行上游 mirror 比对并创建 PR，保留人工审查门

## 适用场景

- 查找可复用的 Codex / Claude Code Agent 技能
- 把个人项目经验沉淀为 SKILL.md 并纳入分组目录
- 用同步脚本在本地扁平目录与仓库分组结构之间转换
- 追踪技能的开源上游并在更新时按证据合并

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L11: Skill-hub 是一个面向 Codex、Claude Code、Antigravity 等 AI 编程工具的中文 Agent 技能库，收集可复用的 `SKILL.md` 自动化实践、AI 编程工作流和提示词模板。仓库当前包含 
> L21: Skill-hub 不是单一提示词合集，而是面向 Agent 使用的技能仓库。每个技能通常包含触发条件、执行步骤、约束、参考资料或脚本，让 AI 编程助手能在相似任务中复用稳定流程。

## 星数曲线

```mermaid
xychart-beta
    title "EthanYoQ/Skill-hub 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c9c9aeca1413` · [字段定义](../../DATASET.md)*
