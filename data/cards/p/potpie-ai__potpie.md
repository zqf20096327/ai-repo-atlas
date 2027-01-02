# potpie-ai/potpie

⭐ 5,837 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/potpie-ai/potpie) · [官网](https://potpie.ai) · 组织维护

**为编码 agent 存储项目上下文图谱的本地 CLI 工具**

Potpie 是一个 Rust 编写的 CLI，在本机为每个项目保存上下文图谱，将代码与背后的决策、历史修复、负责人和约定关联，每条事实保留来源引用。通过 potpie setup 向 Claude Code、Codex、Cursor、OpenCode 等编码 agent 安装技能，agent 在任务前读取图谱、任务后记录所学；数据存于 ~/.potpie 下的 LMDB 数据库，并提供图谱可视化 UI 与 GitHub/Linear/Jira/Confluence 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 CLI + 守护进程架构，图谱存储在 ~/.potpie 的 LMDB 数据库
- 向 Claude Code、Codex、Cursor、OpenCode 安装技能并写入配置块
- potpie ui 提供图谱浏览器可视化项目实体与链接
- 支持 GitHub、Linear、Jira、Confluence 数据源集成

## 适用场景

- 让编码 agent 在改代码前了解项目决策与历史修复
- 团队通过托管主机共享项目上下文图谱
- 检索任务相关的代码约定与负责人信息

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Potpie is a CLI that stores a context graph for each project on your machine. The graph links code to the decisions
> L79: Potpie signs in to the following project tools and installs skills into the following coding agents. To request ano
> L103: People and coding agents use the same `potpie` commands. The CLI sends graph reads and writes to the local daemon 

## 星数曲线

```mermaid
xychart-beta
    title "potpie-ai/potpie 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5808 --> 5839
    line [5810, 5811, 5812, 5816, 5815, 5814, 5816, 5817, 5818, 5820, 5821, 5822, 5823, 5824, 5837, 5837]
```

2026-12-04 5,810 → 2027-01-02 5,837（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ebd82e455907` · [字段定义](../../DATASET.md)*
