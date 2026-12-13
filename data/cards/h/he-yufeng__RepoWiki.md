# he-yufeng/RepoWiki

⭐ 322 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护

**从终端为任意代码库生成 wiki 文档的开源工具**

以 pip 包形式分发的 CLI 工具：扫描代码库后生成结构化 wiki（项目概览、模块文档、Mermaid 架构图、基于 PageRank 的阅读路径），支持 Markdown/JSON/HTML 三种导出与 docsify 静态站点发布到 GitHub Pages。分析依赖 LLM（需自备 API key），但 trace/impact/cycles/testmap/graph 等子命令为无 LLM 调用的本地静态导入图分析。带内容键控 SQLite 缓存实现增量重扫，跳过 .gitignore 与本地密钥文件。定位为 DeepWiki 的开源替代，面向想在本地或 CI 中生成与维护代码库文档的开发者。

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

- CLI-first：pip 安装，Python + SQLite，无 Docker/数据库服务器依赖
- PageRank 排序的阅读路径与 repowiki chat 终端问答（答案带 file:start-end 行级出处）
- 增量重扫：未变更页面跳过 LLM 调用，分析结果存 SQLite 缓存
- trace/impact/cycles/testmap 等零 LLM 的静态导入图分析与 CI exit code

## 适用场景

- 为接手的陌生仓库生成带阅读路径的 wiki 文档
- 在 CI 中检查循环导入与架构边界违规
- 代码评审时按影响范围对 diff 文件排序
- 本地多轮问答并引用到具体代码行

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 
> L53: - **Web viewer + terminal chat**: a three-column browser UI, or `repowiki chat .` for grounded Q&A in the terminal.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 305 --> 323
    line [306, 307, 306, 307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 322]
```

2026-11-14 306 → 2026-12-13 322（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `890dc708c1b5` · [字段定义](../../DATASET.md)*
