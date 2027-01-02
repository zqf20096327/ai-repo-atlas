# ZGMFX01A/OrigRead

⭐ 55 · Kotlin · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ZGMFX01A/OrigRead) · [官网](https://zgmfx01a.github.io/OrigRead/) · 个人维护 · 中文 README

**Android RSS 阅读器：全文阅读与可溯源的 AI 引用**

面向手机与平板的 Android RSS 阅读器，基于 Read You 的阅读基础与 Compose 界面构建。核心功能包括订阅源发现（RSS/Atom/RSSHub/网页列表/JSON API 解析及自建解析规则）、全文抓取、逐段翻译与 TTS、关键词与正则过滤、OPML 导入、分组与收藏。AI 阅读助手支持对文章提问、总结、选段讨论与网页搜索，回答中的引用标记可跳转高亮到原文段落，也可从文章反向跳回对话。AI 配置为可选，普通阅读无需设置；通过 OpenAI 兼容服务接入云端、自托管或本地模型。支持局域网直连同步或自托管 Docker 同步服务器，无托管云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 回答引用可双向跳转：从答案定位原文段落，也可从文章回到对话
- 无需订阅按钮的站点可通过 RSSHub 路由、网页列表、JSON/API 数据转为可订阅源
- 支持 OpenAI 兼容服务，可选云端、自托管或本地模型
- 局域网 TLS 直连配对同步，或 Docker Compose 自托管同步服务器

## 适用场景

- 在 Android 平板上聚合浏览博客与新闻并阅读全文
- 阅读外文文章时保持译文与原文对照
- 对文章内容提问并通过引用核对 AI 回答是否有出处
- 多设备间同步订阅、阅读状态与 AI 对话历史

## 场景标签

`语音合成` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L4:  An Android RSS reader that brings your feeds, full articles, and AI reading tools together.
> L77: OrigRead supports OpenAI-compatible services, so you can choose a cloud provider, a self-hosted service, or a local
> L79: All of this is optional. Feeds and everyday reading work without AI configuration. Start reading, and add the tools

## 星数曲线

```mermaid
xychart-beta
    title "ZGMFX01A/OrigRead 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 54, 55, 55]
```

2026-12-04 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b110dbc77b52` · [字段定义](../../DATASET.md)*
