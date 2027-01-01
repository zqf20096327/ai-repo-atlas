# rozx/Tsukuyomi

⭐ 52 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/rozx/Tsukuyomi) · [官网](https://tsukuyomi.rozx.moe/) · 个人维护 · 中文 README

**给小说读者的 AI 导入、双语阅读与翻译工作台**

Tsukuyomi（月詠）是一款 AI 小说翻译工作台：从网址或 TXT/Markdown/HTML/EPUB 文件提取正文并整理卷章入库，提供逐段对照的双语阅读器、多模型多版本译文对照、批量翻译/润色/校对任务队列。翻译时自动参考术语表、角色设定与记忆库作为上下文；内置月詠助手可查询书内内容并更新术语，支持通过 MCP 让外部 Agent 读写书库。自带 API 密钥（BYOK），数据本地存储，可选端到端加密云同步或 GitHub Gist 同步。提供网页版与 Windows/macOS/Linux Electron 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 导入工作台：从小说网址或 TXT/Markdown/HTML/EPUB 提取正文并整理卷章
- 术语表、角色设定与记忆库作为翻译上下文，多模型译文逐段对照
- 内置日文小说网站（syosetu/kakuyomu 等）导入规则并可检查更新
- 本地嵌入（Transformers.js）做语义检索，支持 MCP 接入外部 Agent

## 适用场景

- 把日文网络小说导入书库，逐段对照阅读译文
- 批量翻译整本书并跟踪任务进度
- 维护术语和角色译名，保持长篇翻译的一致性
- 用本地 Agent 订阅额度处理整本书的分块翻译

## 场景标签

`AI 写作` `文档解析` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L5: **Tsukuyomi（月詠）是一款 AI 小说翻译工作台。** 逐段对照原文，试几种译法，留下最喜欢的那句。
> L78: 接入 OpenAI 兼容接口、Gemini 或 Anthropic。翻译、校对与润色、术语翻译和助手可以各选模型，还能为某一本书单独指定。
> L173: |AI|Vercel AI SDK（OpenAI 兼容 · Google · Anthropic），工具调用循环|

## 星数曲线

```mermaid
xychart-beta
    title "rozx/Tsukuyomi 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-26", "2027-01-01"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-12-03 48 → 2027-01-01 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `62044a57e74d` · [字段定义](../../DATASET.md)*
