# rozx/Tsukuyomi

⭐ 52 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rozx/Tsukuyomi) · [官网](https://tsukuyomi.rozx.moe/) · 个人维护 · 中文 README

**面向小说读者的 AI 导入、阅读与翻译工作台**

Tsukuyomi（月詠）是一款 AI 小说翻译工作台：从小说网站或 TXT/Markdown/HTML/EPUB 文件导入正文并整理卷章，以双语逐段对照阅读，支持多模型译文并存、翻译/润色/校对任务排队。术语表、角色设定与记忆库在翻译时提供上下文；内置日文小说站点抓取规则。用户自带 API 密钥（OpenAI 兼容、Gemini、Anthropic），数据存于本地 IndexedDB，可选 GitHub Gist 同步。提供网页版与 Electron 桌面版，界面支持简繁中文与英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 导入工作台：网址或文件导入并整理卷章，内置 syosetu/kakuyomu 等站点抓取规则
- 术语、角色与记忆库在翻译时自动提供上下文
- 本地嵌入（Transformers.js · WebGPU/WASM）做语义检索，不上传文本
- 支持 MCP，让 Claude Code 等外部 Agent 读写书库、分块翻译

## 适用场景

- 逐段对照翻译日文网络小说和轻小说并保留多种译文
- 维护术语表与角色设定，保证译名和口吻前后一致
- 批量排队翻译多章并查看任务进度
- 把本地 Agent 通过 MCP 接入书库做整本书处理

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: Tsukuyomi · 月詠，AI 小说翻译工作台
> L5: **Tsukuyomi（月詠）是一款 AI 小说翻译工作台。** 逐段对照原文，试几种译法，留下最喜欢的那句。
> L78: 接入 OpenAI 兼容接口、Gemini 或 Anthropic。翻译、校对与润色、术语翻译和助手可以各选模型，还能为某一本书单独指定。

## 星数曲线

```mermaid
xychart-beta
    title "rozx/Tsukuyomi 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-29"]
    y-axis "stars" 45 --> 53
    line [46, 48, 49, 50, 51, 52, 52]
```

2026-11-30 46 → 2026-12-29 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0fc5cb2daab1` · [字段定义](../../DATASET.md)*
