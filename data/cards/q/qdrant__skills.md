# qdrant/skills

⭐ 271 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/qdrant/skills) · [官网](https://skills.qdrant.tech) · 组织维护

**为编码 agent 提供 Qdrant 向量检索工程知识的技能集**

Qdrant 官方维护的 agent skills 仓库，将向量检索的工程决策知识（量化、分片、租户隔离、混合搜索、模型迁移、版本升级）编码为技能供编码 agent 加载。定位是'何时/为何'的方案架构师手册而非文档。提供三种接入方式：通过 llms.txt 引导 agent 自动设置、安装在线实时拉取内容的 Qdrant Advisor 元技能、本地安装完整技能集；支持 Claude Code、Cursor、OpenCode、OpenAI Codex 等多个 agent 目录结构，并配套两个 MCP 服务器。README 声明处于活跃开发中，内容随版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个技能覆盖扩展、容量规划、性能优化、搜索质量、多租户、部署、迁移、升级与六语言 SDK 用法
- Qdrant Advisor 元技能每次会话从 skills.qdrant.tech 实时拉取最新指导
- 支持 Claude Code 插件市场、Cursor Marketplace、npx skills CLI 与手动复制目录四种安装途径
- 附带 Qdrant Docs 与 Qdrant Cloud 两个托管 MCP 服务器

## 适用场景

- 让编码 agent 在写 Qdrant 相关代码时获得扩展与调优决策指导
- 规划 50M 向量单节点搜索变慢时的扩容方案
- 不停机切换嵌入模型或执行版本升级
- 部署前评估 RAM、磁盘、CPU 与节点数

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Skills encode deep Qdrant knowledge so coding agents can make the engineering decisions that determine whether vecto
> L11: Skills are not documentation. Qdrant already has docs in markdown. Skills
> L84: |Skill|Useful for|

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/skills 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 262 --> 272
    line [267, 263, 268, 269, 270, 269, 271, 270, 271, 271]
```

2026-11-02 267 → 2026-12-05 271（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `13efb24d8e37` · [字段定义](../../DATASET.md)*
