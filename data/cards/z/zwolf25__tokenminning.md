# zwolf25/tokenminning

⭐ 38 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**面向 AI 系统的上下文工程方法论与配检工具集**

提出 Tokenminning 上下文工程哲学：按需检索而非预载、压缩冗余、以结构化数据代替叙述、持续清理上下文债务，共 7 条原则与 13 项技术（Stub 模式、升级阶梯、确定性预过滤、零 token 二进制处理等）。附 Python 标准库实现的 CLAUDE.md 检查工具 claude-md-lint、技术指南与 10 个案例研究，数据来源标注 measured/estimated/illustrative。目标读者为使用 Claude Code 等 agent 系统并管理上下文成本的开发者。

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

- 7 条原则与 13 项上下文工程技术（Stub 模式、Escalation Ladder、确定性预过滤等）
- claude-md-lint 工具：纯标准库 Python、只读审计 CLAUDE.md 栈
- 10 个案例研究，指标按 measured/estimated/illustrative 分级标注
- v0.11.0 引入 archive-then-grep 与调度脚本拉取替代实时 MCP 读取

## 适用场景

- 审计并精简 Claude Code 的 CLAUDE.md 常驻上下文
- 为 wiki/文档流水线设计按需检索的上下文架构
- 分析会话转录中的 token 成本与技能使用情况

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Maximize intelligence per token
> L95: > These principles emerged from production Second Brain workflows at a product organization, not theoretical specul
> L153: Practical applications of tokenminning to specific systems:

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-09", "2026-12-23"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-24 36 → 2026-12-23 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `840953951902` · [字段定义](../../DATASET.md)*
