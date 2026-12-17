# he-yufeng/RepoWiki

⭐ 325 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**从终端或浏览器为任意代码库生成 wiki 文档的工具**

以 pip 包形式分发的代码库文档生成器：扫描仓库后产出结构化 wiki（项目概览、模块文档、Mermaid 架构图），基于 PageRank 给出阅读路径，支持 Markdown/JSON/HTML 三种导出，可发布到 GitHub Pages。LLM 调用使用用户自配的 API key，未分析模块的增量重扫可跳过 API 调用。另提供不调用 LLM 的静态分析子命令：符号搜索、调用方查询、调用路径、循环导入检测、变更热点与 diff 阅读顺序排序。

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

- 扫描生成结构化 wiki，含 PageRank 阅读路径与 Mermaid 图
- 内容键控 SQLite 缓存支持增量重扫，未变页面跳过 LLM 调用
- repowiki chat 终端多轮问答，答案带行级来源引用
- trace/callers/callpath/hotspots 等零 LLM 静态分析子命令

## 适用场景

- 为不熟悉的代码库快速生成带阅读指引的文档站
- 在终端中基于代码库做带出处的问答
- code review 前用 diff 排序确定从哪些文件开始看
- 用 CI exit code 检查相对导入与测试覆盖盲区

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)
> L46: - **Offline symbol search**: `repowiki symbols` finds Python classes, functions and class methods by a case-insensi

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 305 --> 326
    line [307, 306, 307, 308, 310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 325]
```

2026-11-18 307 → 2026-12-17 325（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d8ef78795a8f` · [字段定义](../../DATASET.md)*
