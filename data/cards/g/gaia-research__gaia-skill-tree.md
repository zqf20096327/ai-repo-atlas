# gaia-research/gaia-skill-tree

⭐ 23 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/gaia-research/gaia-skill-tree) · [官网](https://gaiaskilltree.com/) · 个人维护

**面向 AI agent 开发者的技能注册表，验证并归因技能作者**

一个开放的 AI agent 技能注册表，按星级分层的技能图谱组织：开发者通过 gaia CLI 提交技能，项目按九类证据（论文、仓库、同行评审、基准结果等）评估并授予铂金至灰色等级，2★ 起上树并永久署名人类作者。支持技能融合（fuse）生成复合技能，提供只读 JSON API、交互式 TUI 与面向 Claude Code 的 Skill Heaven 插件（内置 MCP server）。维护者为个人，接受社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九类证据分级的技能验证与信任等级体系（Platinum 至 Grey）
- gaia CLI 支持扫描、提交、融合、模糊搜索技能
- 提供免认证、无限流的只读 JSON API 与 OpenAPI 3.1 规范
- Skill Heaven 插件通过 /summon 按需加载技能到会话上下文

## 适用场景

- 提交我编写的 agent 技能并获得验证与永久署名
- 在 Claude Code 中按需召唤技能而不占用常驻上下文
- 通过 API 程序化发现和抓取注册表中的技能数据

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: Gaia is not a marketplace of skills, or an installer of some sorts. What we do is we verify your skill, check its ca
> L34: **Keywords:** AI Agent Skill registry • Evidence-Backed Skill Graph • Capability Graph • Model Context Protocol • A
> L271: registry/                 curated registry data and public generated catalogs

## 星数曲线

```mermaid
xychart-beta
    title "gaia-research/gaia-skill-tree 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `52d767fa2dc0` · [字段定义](../../DATASET.md)*
