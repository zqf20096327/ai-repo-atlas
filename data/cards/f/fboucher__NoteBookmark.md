# fboucher/NoteBookmark

⭐ 13 · C# · 推送 2026-12-16 · [GitHub](https://github.com/fboucher/NoteBookmark) · 个人维护

**面向阅读者的笔记与阅读清单应用，含 AI 摘要生成**

作者自述日常使用的个人项目，用于记录阅读文章与博客时的想法并汇总为 Reading Notes 博文。应用分为四个板块：待读文章与笔记管理、RSS/Atom 订阅源跟进、AI 生成阅读摘要、摘要浏览；并提供可离线使用的 Android 客户端（.NET MAUI）。部署方式包括本地 Aspire 运行、azd 一键部署到 Azure Container Apps，或 Docker Compose 部署（需 Keycloak）；AI 提供商可配置 API key、Base URL 与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四大板块：待读管理、RSS 订阅、AI 摘要生成、摘要浏览
- 支持 OpenAI 兼容接口，示例覆盖 OpenCode、OpenRouter、Ollama
- 本地 Aspire 运行 / azd 部署 Azure / Docker Compose 多种运行方式
- .NET MAUI Android 离线客户端

## 适用场景

- 收集每周阅读文章的想法并汇总成阅读笔记博文
- 订阅 RSS 源并挑选文章加入阅读清单
- 为自己读过的文章批量生成 AI 摘要

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L6: I use this project mostly everyday. I build it to help me collecting my thoughts about articles, and blob posts I re
> L12: - **Generate Summary**: where you can generate a summary of the posts you read.

## 星数曲线

```mermaid
xychart-beta
    title "fboucher/NoteBookmark 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2473d2015d61` · [字段定义](../../DATASET.md)*
