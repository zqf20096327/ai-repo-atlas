# OA-Creation/lantern

⭐ 15 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/OA-Creation/lantern) · [官网](https://www.bilibili.com/video/BV1Rf2wzYESh/) · 组织维护 · 中文 README

**面向中文读者的英语原著 AI 阅读器，查词翻译讲解**

Lantern 是给中文读者用的英语原著阅读器，支持 EPUB、PDF、TXT 等格式。核心机制：按用户词汇水平预标注难词与难句译文；选中词句生成带原文引用的讲解卡，按 CEFR 等级调整讲解用词；查词与反馈回流更新生词本、FSRS 复习与书籍难度。AI 通过用户自备的 OpenAI 兼容接口、Anthropic 或 Ollama 服务接入，密钥端到端加密同步。macOS、Windows、iOS、Android 提供安装包，源码构建需 Node.js 22 和 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按词汇水平预标注难词，标注结果存本机，重读不花额度
- 讲解卡引用可点回原文，默认只依据已读部分防剧透
- 生词本按 FSRS 安排复习，原句挖空并回到出处
- 内置 MCP 服务器，Claude Code、Codex 可读取书库和生词

## 适用场景

- 读英语原著时按自己的水平获得词句讲解
- 查过的词自动进生词本并按间隔复习
- 扫描版 PDF 用本机文字识别后阅读
- 通过 Claude Code 等工具读取书库和生词数据

## 场景标签

`文档问答` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Lantern 是一款给中文读者用的英语原著阅读器。它按你的水平提前标出可能不认识的词和难句；选中任何词句，讲解出现在句旁，按你的英语等级来写，引用能点回原文；你的每次查词和反馈，都会让之后的标注和讲解更贴合你。支持 EPUB、P
> L5: **为英语原著而生的阅读器，查词、翻译、问 AI，让读原著更轻松**
> L70: |**MCP**|内置 MCP 服务器，Claude Code、Codex 等可读取书库和生词|

## 星数曲线

```mermaid
xychart-beta
    title "OA-Creation/lantern 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-07 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ad6c844e2712` · [字段定义](../../DATASET.md)*
