# kristyancarvalho/trackr

⭐ 4 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/kristyancarvalho/trackr) · [官网](https://trackr.kristyan.dev) · 个人维护

**自托管新闻阅读器，自带 AI 翻译与摘要（用你自己的 key）**

trackr 由 Python 服务端采集、按相关性排序并存储文章，GTK4 桌面应用（Go 编写）通过 HTTP 与服务端通信，服务端可本机运行或用 Docker 自托管。功能包括多 Profile（各自来源与标签）、跟踪标签、OPML 导入、规则相关性排序（可选用 AI 优化）、文章翻译与摘要、高亮与笔记。AI 功能需用户自带 API key；无 key 时仍可采集和排序新闻。Arch Linux 提供 AUR 安装包，也可自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python 服务端 + GTK4（Go）桌面应用架构，支持本机或 Docker 自托管
- 自带 API key 的文章翻译与 AI 摘要，支持多种 AI 提供商及任意 OpenAI 兼容端点
- 规则相关性排序，可选用 AI 优化
- Profile/标签/笔记/OPML 导入与永久保存的文章

## 适用场景

- 自托管聚合跟踪 Linux 与开源主题的多语言新闻
- 用不同 Profile 分主题管理订阅源和标签
- 阅读外文文章时用自有 API key 做翻译和摘要

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: trackr collects news on the subjects you follow, ranks it by relevance and shows it in a GTK desktop app. It starts
> L48: A Python server collects, ranks and stores articles. A GTK4 app written in Go runs on your desktop and talks to it 
> L84: Bring your own key: OpenRouter, Hugging Face, OpenAI, Anthropic, Google or any OpenAI-compatible endpoint. Without 

## 星数曲线

```mermaid
xychart-beta
    title "kristyancarvalho/trackr 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `072550c033c7` · [字段定义](../../DATASET.md)*
