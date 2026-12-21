# he-yufeng/RepoWiki

⭐ 324 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库在终端/浏览器生成 wiki 文档的开源工具**

以 pip 包形式分发的代码库文档生成器：扫描本地或 URL 仓库，结合 LLM 与确定性静态分析（Python AST、导入图、PageRank）生成结构化 wiki——项目概览、模块文档、Mermaid 架构图、符号索引、测试映射与阅读路径，支持 Markdown/JSON/HTML 三种导出并可发布到 GitHub Pages。提供增量重扫、内容键控缓存以跳过未变更模块的 LLM 调用，以及 `repowiki chat` 终端问答（带行级来源）。需配置 API key，支持 Python 3.x 与 SQLite，无 Docker 与数据库服务器。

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

- LLM 分析 + 确定性静态分析（导入图/PageRank/AST 骨架）生成结构化 wiki
- 增量重扫：未变更页面跳过写入与 LLM 调用，缓存于 SQLite
- 终端 chat 问答，每个回答附行级来源引用
- Markdown/JSON/HTML 三种导出格式与 docsify 静态站点发布

## 适用场景

- 接手陌生代码库时生成带阅读路径的 wiki 文档
- 代码评审前用 diff 排序与热点分析确定阅读顺序
- 在终端用多轮问答理解代码库并追溯行级来源
- 把生成的 wiki 发布到 GitHub Pages 分享给团队

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: RepoWiki — generate wiki docs for any codebase
> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 307 --> 326
    line [308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 324]
```

2026-11-22 308 → 2026-12-21 324（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `64797a63fb07` · [字段定义](../../DATASET.md)*
