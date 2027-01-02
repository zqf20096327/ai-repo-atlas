# xingkaixin/yomitomo

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xingkaixin/yomitomo) · [官网](https://yomitomo.app) · 个人维护 · 中文 README

**本地优先的 PDF/EPUB/网页 AI 阅读伴侣桌面应用**

面向读者的桌面阅读应用，支持网页文章、EPUB/AZW3/MOBI 电子书与 PDF 导入，提供阅读库、高亮、笔记、讨论评论、蒸馏摘录、阅读器问答与微信读书同步。AI 部分通过可配置的 LLM Provider（API key 或本地 Ollama）驱动 @assistant 阅读助手，回复附引用并跳回原文；本地多语言嵌入模型为高亮与笔记建立阅读记忆索引。数据存于 SQLite，API key 存系统钥匙串，处于 early alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持网页文章、EPUB/AZW3/MOBI、PDF 三类导入与阅读
- @assistant 阅读助手回复附引用并跳回来源文本
- 本地嵌入模型建立阅读记忆，全文可检索
- 数据本地存储，API key 存系统钥匙串

## 适用场景

- 在桌面端集中管理电子书、PDF 与网页文章的阅读笔记
- 阅读中通过 @assistant 与 AI 讨论段落内容
- 跨库搜索过往高亮与判断记录
- 同步并汇总微信读书的笔记与阅读统计

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Yomitomo is a local-first AI reading companion desktop app. The desktop app handles web article, EPUB/AZW3/MOBI eboo
> L16: - Reading assistants: mention `@assistant` in a discussion, ask an assistant to add a thought under a highlight, or
> L129: 2. Create an LLM provider on the Providers page, then enter the base URL, API key, and model name.

## 星数曲线

```mermaid
xychart-beta
    title "xingkaixin/yomitomo 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-18", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `efda6fb6827e` · [字段定义](../../DATASET.md)*
