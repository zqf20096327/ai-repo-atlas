# he-yufeng/RepoWiki

⭐ 320 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**从命令行或浏览器为任意代码库生成 wiki 文档的工具**

以 pip 包形式分发的 CLI 工具：对代码库做静态扫描（导入解析、PageRank 排序），调用 LLM 生成结构化 wiki——项目概览、模块文档、Mermaid 架构图、符号索引、测试映射与知识卡片，可导出 Markdown/JSON/HTML 或发布为 docsify 静态站。增量重扫依赖内容键控的 SQLite 缓存跳过未变更模块的 LLM 调用。另提供 repowiki chat 终端问答（带行级来源引用）及纯静态分析命令 trace/impact/cycles/check-imports/graph/diff。依赖 Python 与 SQLite，无需 Docker 或数据库服务器。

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

- LLM 生成结构化 wiki，支持 Markdown/JSON/HTML 三种导出
- 增量重扫：SQLite 缓存使未变更模块不重复调用 LLM
- 纯本地静态分析命令：trace 导入链、impact 影响面、cycles 循环检测、架构边界检查
- 终端 chat 多轮问答，回答附带 file:start-end 行级来源

## 适用场景

- 为不熟悉的代码库生成入门 wiki 和阅读路径
- 提交前按重要性排序查看 diff 涉及的文件
- 在 CI 中检查循环导入与架构分层规则
- 发布项目文档站到 GitHub Pages

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L45: - **Incremental re-runs**: the output directory keeps a `.repowiki-state.json` mapping each page to the inputs that
> L53: - **Web viewer + terminal chat**: a three-column browser UI, or `repowiki chat .` for grounded Q&A in the terminal.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 300 --> 320
    line [301, 306, 305, 306, 307, 306, 307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 319]
```

2026-11-08 301 → 2026-12-08 319（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `784b54018929` · [字段定义](../../DATASET.md)*
