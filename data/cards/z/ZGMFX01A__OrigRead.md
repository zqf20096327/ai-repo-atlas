# ZGMFX01A/OrigRead

⭐ 51 · Kotlin · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/ZGMFX01A/OrigRead) · [官网](https://zgmfx01a.github.io/OrigRead/) · 个人维护 · 中文 README

**Android RSS 阅读器：全文阅读与 AI 引用溯源回原文**

面向手机与平板的 Android RSS 阅读器，基于 Read You 衍生，使用 Kotlin/Jetpack Compose 构建。功能包括：RSS/Atom 订阅与源发现（支持 RSSHub 路由、WordPress API、页面列表解析与自定义解析规则）、全文抓取、段落翻译与 TTS、OPML 导入、关键词/正则过滤、平板双栏布局。AI 部分提供文章问答、摘要与双向引用：AI 回答中的标记可跳转并高亮原文段落，文章中的标记也可跳回对话。AI 功能可选，不配置亦可正常阅读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 回答与原文的双向引用跳转：答案→高亮原文，文章→返回对话
- 无 RSS 的网站源发现：RSSHub 路由、WordPress API、JSON/API 与解析规则
- OpenAI 兼容服务接入，支持云端、自托管或本地模型服务，并提供 MCP 工具连接
- Material You 界面与平板大屏布局，支持 ARM64 Android 8.0+

## 适用场景

- 订阅博客与新闻站点，在应用内读全文并保存译文
- 对长文提问并循引用回到原文核对 AI 回答
- 为没有订阅按钮的网站配置解析规则转为订阅源
- 对比多篇同一事件的报道并追问差异

## 场景标签

`语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L4:  An Android RSS reader that brings your feeds, full articles, and AI reading tools together.
> L79: All of this is optional. Feeds and everyday reading work without AI configuration. Start reading, and add the tools

## 星数曲线

```mermaid
xychart-beta
    title "ZGMFX01A/OrigRead 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 41 --> 52
    line [42, 46, 47, 48, 49, 50, 51, 51]
```

2026-11-06 42 → 2026-12-06 51（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `55a6b9509331` · [字段定义](../../DATASET.md)*
