# soyenriquerocha/claude-db

⭐ 27 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/claude-db) · [官网](https://tododeia.com) · 个人维护

**为 Claude Code 提供多范式数据库设计、审计与迁移技能**

以 Claude Code 插件和 Vercel Skills 形式发布的数据库专家技能包，覆盖关系、文档、键值、宽列、向量、时序、图七类范式。核心机制：审计输出 Design & Integrity 与 Performance & Scale 两条独立 0–100 评分，按检测到的范式切换权重，发现项附带证据与可运行验证命令；Tier 0 完全离线，Tier 1/2 经只读连接或运行时统计做实况检查；修复需用户逐项确认 diff，破坏性迁移需回输对象名。MIT 许可，由个人开发者维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轴独立评分（Design & Integrity / Performance & Scale），不混合计算
- 23 个审计模块（M0–M22），覆盖建模、索引、并发、迁移安全等
- Tier 0 全离线审计，无需 API key；Tier 1 连接只读并有 PreToolUse 钩子约束
- opt-in 修复器：预览 diff、拒绝脏 git 树、破坏性操作仅作建议

## 适用场景

- 在写 schema 前让工具推荐数据库引擎并起草模型
- 对现有 schema 做双轴审计拿到优先级排序的问题清单
- 生成可回滚、锁感知的迁移文件并逐项确认落盘
- 在离线环境下基于 ORM/迁移文件做静态审计

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  The multi-paradigm database expert for Claude Code.
> L22: `claude-db` is that reviewer. It is honest by construction: every finding ships with observed evidence and a runnab

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/claude-db 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-21", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-12 26 → 2026-12-25 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `61b9d479e9c5` · [字段定义](../../DATASET.md)*
