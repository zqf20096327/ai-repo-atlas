# he-yufeng/RepoWiki

⭐ 324 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成结构化 wiki 文档的命令行/网页工具**

开源的 DeepWiki 替代工具：扫描代码库后用 LLM 生成包含项目概览、模块文档、Mermaid 架构图与 PageRank 阅读路径的结构化 wiki，支持 Markdown/JSON/HTML 三种导出及 GitHub Pages 发布。附带多项零 LLM 的确定性静态分析：符号索引、调用者/被调用者查询、调用路径、测试映射、热点与 diff 审查排序。扫描尊重 .gitignore 并默认跳过密钥文件，支持增量重扫与 SQLite 内容缓存以省 API 调用。CLI 优先，仅需 Python 与 SQLite，无 Docker 与数据库服务。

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

- LLM 生成结构化 wiki，含 Mermaid 架构图与 PageRank 起始阅读路径
- Markdown/JSON/HTML 三种导出，可发布到 GitHub Pages
- 零 LLM 的静态分析：callers/callees/callpath/testmap/hotspots/diff 排序
- 增量重扫 + 内容键控 SQLite 缓存，未变更模块不重复调用 API

## 适用场景

- 接手陌生代码库时快速生成带阅读路径的文档
- 代码评审前用 diff 排序确定从哪些文件看起
- 在终端对代码库做多轮溯源问答（答案附行级来源）
- 在 CI 中检测相对导入缺失或未被测试引用的文件

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L1: RepoWiki — generate wiki docs for any codebase
> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 305 --> 326
    line [306, 307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324]
```

2026-11-19 306 → 2026-12-18 324（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2bccb0daf44c` · [字段定义](../../DATASET.md)*
