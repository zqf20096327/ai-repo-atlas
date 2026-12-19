# he-yufeng/RepoWiki

⭐ 324 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库从终端或浏览器生成 wiki 文档的 CLI 工具**

开源的 DeepWiki 替代方案：扫描本地或 URL 代码库，生成含项目概览、模块文档、Mermaid 架构图、PageRank 阅读路径的结构化 wiki，可导出 Markdown/JSON/HTML 并发布到 GitHub Pages。内置基于 TF-IDF 的检索问答（repowiki chat），回答附行级来源引用；另提供零 LLM 的静态分析子命令：调用图查询、测试映射、变更热点、diff 审阅顺序、导入链追踪等。增量扫描用 SQLite 缓存避免重复调用 LLM API。面向希望理解和维护代码库的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装即可用本地仓库，CLI 优先，无需 Docker 与数据库服务器
- 支持 Markdown/JSON/HTML 三种导出格式与 GitHub Pages 静态站点发布
- 多种零 LLM 静态分析：PageRank 阅读路径、调用图、热点排名、diff 审阅顺序
- 终端问答（repowiki chat）附文件行级来源引用，多轮对话

## 适用场景

- 快速为陌生代码库生成结构化的 wiki 文档
- 通过终端问答查询代码库具体函数/文件实现细节
- 确定哪些文件最需要优先审阅/重构
- 将 wiki 发布到 GitHub Pages 分享给团队

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 
> L63: - **CLI-first** — no Docker, no database server, no browser required.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 306 --> 326
    line [307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 324]
```

2026-11-20 307 → 2026-12-19 324（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `261e48062358` · [字段定义](../../DATASET.md)*
