# gitstore-dev/GitStore

⭐ 20 · Go · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/gitstore-dev/GitStore) · [官网](https://gitstore.dev) · 组织维护

**为团队和 AI agent 提供基于 Git 的商品目录管理**

一个开源的 Git-backed 无头电商平台：商品、变体、分类与集合以 Markdown+YAML frontmatter 文件形式管理，而非 CMS 数据库记录。开发者、运营人员和 AI agent 通过标准 Git 工作流编辑文件，变更经 pre-receive 结构校验与 post-receive 准入检查后通过 GraphQL 查询。定位是给 agent 修改目录内容提供可审计历史、可评审 diff 与可回滚操作。项目处于早期开发阶段，API 可能破坏性变更；许可证为 AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 商品目录以 Markdown+YAML frontmatter 文件管理
- 通过 pre-receive 校验与 post-receive 准入机制过滤无效变更
- 准入后的目录状态经 headless GraphQL API 暴露
- 复用 Git 的分支、diff、评审、回滚机制管理目录生命周期

## 适用场景

- 让 AI agent 批量生成商品描述、更新价格、本地化目录
- 电商团队用 Git 工作流评审商品目录变更
- 需要可审计、可回滚的商品目录运维场景

## 场景标签

 · 领域:电商/无头商务

## 证据(README 行号)

> L8: GitStore is an open-source Git-backed commerce platform where product catalogues are managed as plain files instead 
> L10: Products, product variants, categories, and collections are Markdown files with structured YAML frontmatter. Develo
> L24: - **Automation-friendly**: AI agents can generate and update catalogue content through file operations and standard

## 星数曲线

```mermaid
xychart-beta
    title "gitstore-dev/GitStore 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `aeb590fa997f` · [字段定义](../../DATASET.md)*
