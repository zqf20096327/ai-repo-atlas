# DevXDojo/MrRSS

⭐ 2,708 · Go · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/DevXDojo/MrRSS) · [官网](https://mrrss.ch3nyang.top/) · 组织维护 · 中文 README

**跨平台桌面 RSS 阅读器，内置 AI 翻译摘要**

用 Go 与 Wails v3 + Vue.js 构建的跨平台桌面 RSS 阅读器，支持 URL、XPath、脚本、Newsletter 等多种订阅方式，内置过滤器与脚本自动化系统，可对接 Obsidian、Notion、FreshRSS、RSSHub。AI 功能包括文章标题与内容的自动翻译、摘要生成、推荐，以及基于 OpenAI 兼容 Chat Completions 端点的流式文章对话；另提供 headless 服务器版（Docker 或源码构建）暴露本地 REST API，并发布可供 Codex 调用的 skills 包。提供 Windows/macOS/Linux 安装包与便携版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动翻译文章标题与内容并生成摘要
- 桌面端文章对话，流式输出，使用 OpenAI 兼容端点
- 支持 URL、XPath、脚本、Newsletter 等订阅方式
- 提供 headless 服务器模式与本地 REST API

## 适用场景

- 订阅并集中阅读多来源 RSS 内容
- 用 AI 翻译外文文章并快速获取摘要
- 通过脚本和过滤器自动化处理订阅内容
- 以 Docker 服务器版做 API 集成

## 场景标签

`文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L17: - 🌐 **Auto-Translation & Summarization**: Automatically translate article titles and content, and generate concise 
> L18: - 🤖 **AI-Enhanced Features**: Integrated advanced AI technology for translation, summarization, recommendations, an
> L19: - 💬 **Article chat**: In the desktop app, watch replies appear as they are generated with streaming OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "DevXDojo/MrRSS 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2666 --> 2714
    line [2670, 2672, 2674, 2677, 2681, 2684, 2686, 2688, 2691, 2695, 2696, 2698, 2701, 2699, 2701, 2699, 2700, 2702, 2701, 2703, 2705, 2706, 2708, 2710, 2708, 2708]
```

2026-11-27 2,670 → 2026-12-26 2,708（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a3c602af035a` · [字段定义](../../DATASET.md)*
