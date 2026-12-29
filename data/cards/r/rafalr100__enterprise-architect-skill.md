# rafalr100/enterprise-architect-skill

⭐ 14 · MIT · 推送 2026-06-28 · [GitHub](https://github.com/rafalr100/enterprise-architect-skill) · 个人维护

**让 Claude 以企业架构师身份产出架构文档的 Claude Skill**

一个以指令形式加载的 Claude Skill，不运行进程、不暴露工具、不连接外部系统；安装文件夹后由 Claude 在相关提问时自动激活。工作机制为 discovery-first：先提出影响答案的探索性问题，再按七步循环产出 ADR、参考/目标架构、能力地图、标准、权衡分析与分受众（董事会/方案架构师/工程）的架构演示文稿；内置 TOGAF、Zachman、C4、Wardley、DDD 作为思考框架但不向读者复述框架名。参考文件按需加载以节省上下文；MIT 许可。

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

- discovery-first 机制：产出前先提出影响答案的探索性问题
- 同一架构按受众分层输出（C-level/方案架构师/工程）
- 产出 ADR、目标/参考架构、能力地图、标准、权衡分析等 EA 工件
- SKILL.md 采用 PRIMACY/MIDDLE/RECENCY 三区结构组织指令

## 适用场景

- 让 Claude 产出单体迁移微服务的目标架构与迁移路径
- 生成构建 vs 采购的权衡分析并给出单一建议
- 把参考架构改写成董事会决策用的演示文稿
- 为支付域生成能力地图

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9:  A reusable Claude Skill that makes Claude operate as a world-class Enterprise Architect
> L14: > **This is a Claude Skill, not an MCP server.** It adds *expertise and behaviour* — a way of thinking and a set of

## 星数曲线

```mermaid
xychart-beta
    title "rafalr100/enterprise-architect-skill 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-09 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a1a12aa6fa8b` · [字段定义](../../DATASET.md)*
