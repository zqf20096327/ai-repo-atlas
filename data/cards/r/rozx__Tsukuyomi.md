# rozx/Tsukuyomi

⭐ 49 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/rozx/Tsukuyomi) · [官网](https://tsukuyomi.rozx.moe/) · 个人维护 · 中文 README

**给小说读者的 AI 导入、阅读与翻译工作台**

Tsukuyomi（月詠）是一个面向小说的 AI 工作台：提供小说网址或 TXT/Markdown/HTML/EPUB 文件后自动提取正文并整理卷章导入书库，支持原文译文逐段对照阅读、整章或单段翻译/润色/校对。翻译时自动携带术语表、角色设定与记忆库上下文，可开启本地嵌入做语义检索；任务中心管理批量翻译队列。BYOK 模式使用用户自己的 API Key，数据保存在本机 IndexedDB，提供网页版与 Electron 桌面版。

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

- 术语表、角色设定与记忆库作为翻译上下文，支持本地嵌入语义检索
- BYOK 接入 OpenAI 兼容接口、Gemini 和 Anthropic，按任务分别指定模型
- 通过 MCP 让 Claude Code 等本地 Agent 读写书库与分块翻译
- 网页版与 Windows/macOS/Linux 桌面版共用一套代码

## 适用场景

- 把日文网络小说和轻小说翻译成中文或英文阅读
- 按段落对照原文与多个版本的译文并润色校对
- 用术语表和角色设定保持长篇翻译译名一致
- 多设备间通过 GitHub Gist 同步书库和记忆

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **面向小说的 AI 导入、阅读与翻译工作台**
> L52: 接入 OpenAI 兼容接口、Gemini 和 Anthropic。翻译、校对 / 润色、术语翻译和助手可以分别指定默认模型，单本书还能单独覆盖。

## 星数曲线

```mermaid
xychart-beta
    title "rozx/Tsukuyomi 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-12-02", "2026-12-05", "2026-12-11"]
    y-axis "stars" 41 --> 50
    line [42, 43, 44, 46, 48, 49, 49]
```

2026-11-12 42 → 2026-12-11 49（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5c2fcc36f1da` · [字段定义](../../DATASET.md)*
