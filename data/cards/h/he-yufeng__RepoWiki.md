# he-yufeng/RepoWiki

⭐ 331 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源 CLI/Web 工具**

通过 pip 安装的命令行工具，扫描本地或远程代码库后生成结构化 wiki：项目总览、模块文档、Mermaid 架构图、基于 PageRank 的阅读路径、符号索引，并支持带行号引用的问答与 Markdown/JSON/HTML/GitHub Pages 导出。分析管线分扫描、依赖图、LLM 四遍分析、SQLite 缓存、导出五步；大量静态分析功能（热点、死代码、密钥审计等）不依赖 LLM。扫描默认跳过 .env 等常见秘密文件，支持 .gitignore。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地代码库扫描生成含 PageRank 阅读路径的结构化 wiki
- CLI 问答 chat 命令，带行号引用
- 大量不依赖 LLM 的静态分析（死代码、循环依赖、密钥/TODO/异常审计等）
- 内容哈希缓存的 SQLite 增量重扫描

## 适用场景

- 快速为陌生开源仓库生成阅读导览文档
- 团队为新入职者准备项目架构说明页
- 审计 Python 代码中的硬编码密钥与异常处理

## 场景标签

`文档问答` `AI 写作` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki**: project overview, per-module docs, architecture diagrams, a PageRank reading path, cross-lin
> L91: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, reading

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 317 --> 332
    line [319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 330, 331, 331]
```

2026-12-04 319 → 2027-01-02 331（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d7c5607cee1b` · [字段定义](../../DATASET.md)*
