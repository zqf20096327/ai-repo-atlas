# deusyu/translate-book

⭐ 2,626 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**用 AI agent 整本翻译书籍并生成双语对照的技能与 CLI 工具包**

以 Agent Skill 与 CLI 两种形式提供整本书翻译流程：导入 EPUB、MOBI、AZW3、PDF、DOCX、TXT、Markdown 等格式，由 agent 分块翻译，逐段生成双语 HTML 对照页，或导出为 EPUB、Word、PDF。按 chunk 保存进度可断点续翻，维护共享术语表以统一人名术语，可选择保留部分章节原文。要求宿主 agent 支持并行子代理，并安装 Python 3.9+、Pandoc 与 Calibre；翻译费用由所用的模型提供方收取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 EPUB/MOBI/AZW3/PDF/DOCX/TXT/Markdown 导入，导出双语 HTML、EPUB、Word、PDF
- 按 chunk 保存进度，新运行可复用仍有效的翻译
- 共享术语表统一人名与术语，改动前可查看受影响分块
- convert.py/run_state.py/merge_and_build.py 组成可搭配任意 agent 的 CLI 流程

## 适用场景

- 把整本英文书翻译成中文并逐段对照阅读
- 翻译过程中统一多章节的人名与术语
- 只翻译正文、保留版权页与索引为原文
- 用自建 agent 配合 CLI 脚本完成分块翻译与 EPUB 重建

## 场景标签

 · 领域:翻译/内容处理工具

## 证据(README 行号)

> L14: `translate-book` is an open-source Agent Skill and CLI toolkit for translating entire books with AI.
> L15: Import EPUB, MOBI, AZW3, PDF, DOCX, TXT, Markdown or another supported format. Compare the original and translation
> L50: Use the CLI tools to split the book with `convert.py` and identify chunks to translate with `run_state.py plan`. Yo

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2458 --> 2641
    line [2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621, 2623, 2626]
```

2026-11-26 2,473 → 2026-12-25 2,626（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `593bb1029ad6` · [字段定义](../../DATASET.md)*
