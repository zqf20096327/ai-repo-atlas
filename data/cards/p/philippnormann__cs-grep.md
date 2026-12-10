# philippnormann/cs-grep

⭐ 31 · Rust · MIT · 推送 2026-11-11 · [GitHub](https://github.com/philippnormann/cs-grep) · 个人维护

**给 CS 研究者：本地 DBLP 论文索引 CLI/TUI/Web 搜索工具**

基于 Rust 的计算机科学文献本地搜索工具：从 DBLP 构建本地 SQLite/FTS5 索引，支持在标题、作者、摘要、venue、年份、rank、tag、DOI 字段上使用带 AND/OR/NOT 与 WHERE 过滤的查询语言检索。提供 CLI、TUI 和可部署的 Web UI（含 HTTP API），可按 bundle 选择 security/ml/se/hci 等会议目录，结果可导出 CSV/JSON/BibTeX。摘要富集为可选功能，可通过 OpenAlex/Semantic Scholar/OpenReview 的 API key 提升限流与覆盖。需 Rust 1.95+，经 cargo/nix 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 DBLP 构建本地 SQLite/FTS5 索引，CLI/TUI/浏览器三种检索入口
- 表达性查询语言：短语、前缀匹配、AND/OR/NOT 与 venue/year/rank/tag/doi 过滤
- 支持自定义 venue 目录（config.yaml 合并/覆盖），Web UI 支持共享与 HTTP API
- 可选摘要富集，支持 OpenAlex/Semantic Scholar/OpenReview key 改善限流

## 适用场景

- 本地快速检索计算机科学会议论文并导出 BibTeX
- 为课题组部署一个共享的论文搜索 Web 实例
- 在脚本中用查询语言批量筛选某方向近年高 rank venue 论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: `cs-grep` builds a local SQLite/FTS5 index from DBLP and gives you a clean CLI
> L13: - Search across configurable computer science venue catalogs.

## 星数曲线

```mermaid
xychart-beta
    title "philippnormann/cs-grep 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-12-03", "2026-12-10"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-11 28 → 2026-12-10 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c156b1f12ec5` · [字段定义](../../DATASET.md)*
