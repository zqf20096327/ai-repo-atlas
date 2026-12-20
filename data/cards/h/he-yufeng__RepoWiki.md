# he-yufeng/RepoWiki

⭐ 324 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成结构化 wiki 文档的 CLI/Web 开源工具**

以 Python 包形式分发，扫描代码库后生成结构化 wiki：项目概览、模块文档、Mermaid 架构图、PageRank 阅读路径、符号索引、测试映射与热点排名。生成过程调用 LLM API（支持配置 DeepSeek/OpenAI/Anthropic 等 key），同时提供零 LLM 调用的静态分析子命令（callers/callees/dataflow/symbols 等）。输出 Markdown/JSON/HTML 三种格式，支持增量重扫、SQLite 内容缓存、TF-IDF 检索索引与终端多轮问答。仅支持 Python（及部分 JS/TS）导入解析，依赖 Python + SQLite，无需 Docker 或数据库服务器。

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

- pip 安装、CLI 优先，无需 Docker 与数据库服务器
- wiki 生成 + PageRank 阅读路径 + 符号索引 + 测试映射
- 多个零 LLM 调用的确定性静态分析命令（callers/callees/dataflow/trace 等）
- 增量缓存复用：未变更模块跳过 LLM 调用，输出 Markdown/JSON/HTML 与 GitHub Pages 站点

## 适用场景

- 接手陌生代码库时生成分模块阅读文档与起始页
- 代码评审前用 diff 排序和热点分析确定审阅顺序
- 在终端对代码库做多轮带来源问答
- 把生成的 wiki 直接发布到 GitHub Pages 供团队查阅

## 场景标签

 · 领域:开发者工具/代码理解

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)
> L63: - **Web viewer + terminal chat**: a three-column browser UI, or `repowiki chat .` for grounded Q&A in the terminal.

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 306 --> 326
    line [307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 324]
```

2026-11-21 307 → 2026-12-20 324（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `47f3d74c6d93` · [字段定义](../../DATASET.md)*
