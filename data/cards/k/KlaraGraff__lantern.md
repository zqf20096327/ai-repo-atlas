# KlaraGraff/lantern

⭐ 13 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/KlaraGraff/lantern) · [官网](https://github.com/KlaraGraff/lantern/releases) · 个人维护 · 中文 README

**给语言学习者的 AI 阅读器：解释带上下文、引用回原文**

macOS/Windows 桌面电子书阅读器，本地优先，使用用户自备的 AI 服务。每次 AI 请求自动附带读者 CEFR 等级（或雅思/托福等换算）、阅读进度、选区上下文与全书检索结果；回答内联角标引用，点击可跳回书中对应句子。内置全文索引与可选 embedding 语义检索、人物别名表、按读书行为累积的四档词汇掌握度与 FSRS 复习，并提供 MCP 服务器（29 个工具）供外部 agent 读取阅读数据。不支持 DRM 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 回答自动携带等级、进度、上下文，无需用户每次说明
- 回答内联引用可点击跳回书中原句，支持跨书跳转
- 从阅读行为累积词汇掌握度（读到不查自动升级）
- 内置 MCP 服务器，Claude Code/Codex 可读取书库与阅读数据

## 适用场景

- 读英文书时按自己的语言水平获得就地解释并核对原文
- 把书库和生词本交给外部 agent 做选书或整理
- 扫描版 PDF 本地 OCR 后边识别边读
- 从读书过程中自然积累生词并按来由分组复习

## 场景标签

`RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: **把 AI 放进书里，而不是把书搬进聊天窗口。**
> L21: **Lantern 是反过来做的。** macOS / Windows 桌面阅读器，本地优先，用你自己的 AI 服务。那些你懒得每次交代的事，它一开始就知道。
> L175: 2. **填一个 AI 服务** —— 「设置 → AI 配置」，填 OpenAI 兼容 API、Anthropic、Ollama 或自建网关。密钥只存在这台设备上。

## 星数曲线

```mermaid
xychart-beta
    title "KlaraGraff/lantern 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13]
```

2026-12-04 10 → 2026-12-06 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `011f3ccfdd67` · [字段定义](../../DATASET.md)*
