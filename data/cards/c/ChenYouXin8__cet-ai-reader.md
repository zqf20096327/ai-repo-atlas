# ChenYouXin8/cet-ai-reader

⭐ 3 · Vue · MIT · 推送 2026-10-15 · [GitHub](https://github.com/ChenYouXin8/cet-ai-reader) · 个人维护 · 中文 README

**四六级考生的浏览器内真题 AI 精读伴学工作台**

本地运行、纯前端的四六级真题精读工具：内置 24 篇历年真题，可同步公开 Markdown 题库并合并自建试卷。点击单词获得音标、语境释义与考点搭配，点击句子获得译文、考点词与长难句结构分析；5 题连做判分后可让 AI 逐项剖析干扰项。通过任意 OpenAI 兼容 /chat/completions 接口接入大模型，SSE 流式输出；无后端与账号，做题记录、错题集、生词本存于 localStorage，支持 Anki/CSV 导出与 JSON 备份恢复。AI 功能需 API Key，阅读与做题无需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 点击单词/句子即时获得结构化解析，划选短语按语境分析
- 接入任意 OpenAI 兼容 /chat/completions 接口，SSE 流式输出
- 5 题连做判分并让 AI 逐项分析干扰项陷阱
- 无后端：学习数据存 localStorage，支持 Anki/CSV 导出与 JSON 备份恢复

## 适用场景

- 备考四六级时逐句精读历年真题
- 把错题里的生词导出到 Anki 复习
- 让 AI 解释阅读题错误选项的出题陷阱

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L24: CET-AI-Reader is a **local, browser-based intensive-reading workbench** for China's CET-4 / CET-6 real exam papers.
> L45: |Model access|Any **OpenAI-compatible** `/chat/completions` endpoint, consumed with native `fetch` + `ReadableStrea
> L111: CET-AI-Reader 是一个**本地运行、浏览器内使用的四六级真题精读工作台**。它内置历年四六级真题，并在其上叠加一个 OpenAI 兼容的大模型：点击任意单词或句子即可获得结构化解析，完成 5 题连做后还能让 AI 逐

## 星数曲线

```mermaid
xychart-beta
    title "ChenYouXin8/cet-ai-reader 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e00e452346aa` · [字段定义](../../DATASET.md)*
