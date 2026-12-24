# he-yufeng/RepoWiki

⭐ 327 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**从代码库生成 wiki 文档的开源终端/浏览器工具**

以 Python CLI 与 Web UI 形式提供的代码库 wiki 文档生成器：扫描仓库后生成项目概览、模块文档、Mermaid 架构图、符号索引、PageRank 阅读路径与知识卡片，支持 Markdown/JSON/HTML 导出与本地终端问答。依赖外部 LLM API key（DeepSeek/OpenAI/Anthropic 等），同时内置大量零 LLM 调用的确定性静态分析（调用图、数据流、死代码候选、循环导入、受影响测试）。遵守 .gitignore 并默认跳过密钥文件，提供增量重扫与内容键控 SQLite 缓存以复用未变更模块的分析结果。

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

- LLM 生成结构化 wiki + Mermaid 图 + PageRank 起点阅读路径
- 确定性静态分析套件：callers/callees/callpath/dataflow/cycles/dead-code 均零 LLM 调用
- 增量扫描与内容键控缓存，未变更模块不重复消耗 API 调用
- 导出 Markdown/JSON/HTML，支持本地仓库扫描与 repowiki chat 终端问答

## 适用场景

- 为新接手的代码库生成入门 wiki 与阅读路径
- 代码评审前按 PageRank 与爆炸半径排序 diff 文件
- 用 --check 退出码在 CI 中检查死代码/未用导入/导出违规
- 通过静态调用图查询某函数的调用者与被调用者

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L32: # set your API key (DeepSeek, OpenAI, Anthropic, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 309 --> 328
    line [310, 312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327]
```

2026-11-25 310 → 2026-12-24 327（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `0f82c749dc2a` · [字段定义](../../DATASET.md)*
