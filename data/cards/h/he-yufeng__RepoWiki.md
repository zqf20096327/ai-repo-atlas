# he-yufeng/RepoWiki

⭐ 325 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**开发者的开源 DeepWiki 替代品：从代码库生成 wiki 文档**

以 pip 安装的 CLI 与 Web 工具，扫描任意代码库生成结构化 wiki：项目概览、模块文档、Mermaid 架构图与 PageRank 阅读路径，支持 Markdown/JSON/HTML 三种导出并可发布到 GitHub Pages。LLM 调用需自备 API key，带增量缓存与失败重试；同时提供大量零 LLM 的确定性分析（调用图、符号搜索、循环依赖检测、diff 审阅排序）。依赖仅 Python + SQLite，无需 Docker 或数据库服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 生成结构化 wiki，导出 Markdown/JSON/HTML 并可直发 GitHub Pages
- 终端多轮问答 repowiki chat，回答附带文件与行级来源
- 内容键控 SQLite 缓存的增量重扫，未变更页面不触发 LLM 调用
- 零 LLM 的确定性分析：调用图、callpath、符号索引、变更热点、循环导入检测

## 适用场景

- 接手陌生代码库时生成带阅读路径的 wiki 文档
- 代码评审前用 diff 排序确定从哪些文件看起
- 在终端对代码库做行级溯源的多轮问答
- CI 中检测循环导入与未被测试覆盖的文件

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L40: - **Structured wiki** — project overview, per-module docs, auto-detected architecture with Mermaid diagrams, and a 
> L58: - **Web viewer + terminal chat**: a three-column browser UI, or `repowiki chat .` for grounded Q&A in the terminal.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 305 --> 326
    line [307, 306, 307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325]
```

2026-11-17 307 → 2026-12-16 325（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `1c5a70585626` · [字段定义](../../DATASET.md)*
