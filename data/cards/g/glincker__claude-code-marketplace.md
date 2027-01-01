# glincker/claude-code-marketplace

⭐ 41 · Shell · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/glincker/claude-code-marketplace) · [官网](https://www.glincker.com/) · 组织维护

**Claude Code 社区插件市场：面向开发者的 SDLC agent 集合**

以 Claude Code marketplace 形式组织的社区 agent 与技能集合，通过 /plugin 命令安装，覆盖 23+ 个专用 agent：多 agent 并行代码审查（安全/性能/测试/架构/风格五视角）、YAML 工作流编排、自然语言数据库查询（支持 PostgreSQL/MySQL/MongoDB/SQLite/Redis）、100+ API 连接器（含 OAuth/JWT 认证处理）、代码迁移与文档/测试生成。使用方需先具备 Claude Code 环境，按 SKILL.md 结构贡献新技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 agent 并行的多视角代码审查系统
- YAML 配置的技能链式编排框架
- 自然语言查询数据库并生成优化与索引建议
- 100+ API 的自然语言连接器，处理 OAuth/JWT

## 适用场景

- 为项目运行多 agent 代码审查与 OWASP 安全扫描
- 用自然语言查询数据库并生成 SQL
- 迁移遗留代码（Python 2→3、React 类组件→Hooks）
- 搭建 CI/CD 与部署自动化流水线

## 场景标签

`多智能体` `代码审查` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Community-Driven Agent Marketplace** - A comprehensive collection of specialized agents, automation workflows, a
> L62: /plugin marketplace add https://github.com/GLINCKER/claude-code-marketplace
> L214: ├── SKILL.md           # Required: Skill definition with YAML frontmatter

## 星数曲线

```mermaid
xychart-beta
    title "glincker/claude-code-marketplace 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-22", "2026-12-30", "2027-01-01"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-12-03 38 → 2027-01-01 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `961a9bf1c1a9` · [字段定义](../../DATASET.md)*
