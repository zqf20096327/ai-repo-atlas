# raphaelstolt/llms-txt-php

⭐ 34 · PHP · MIT · 推送 2026-11-19 · [GitHub](https://github.com/raphaelstolt/llms-txt-php) · 个人维护

**PHP 开发者读写与校验 llms.txt 文件的库**

面向 PHP 应用的 llms.txt 格式处理库，覆盖创建/序列化、从文件/URL/字符串解析、按规范校验必填与推荐元素、基于链接关系与 URL 约定发现 llms.txt 和 Markdown 资源、把链接文档展开为 XML LLM 上下文或 llms-full.txt，以及在 HTML 中嵌入与提取 text/llms.txt 块。无 Composer 运行时依赖，通过 Composer 安装；命令行功能由配套的 stolt/llms-txt-php-cli 包提供。README 声明开发过程使用 AI 辅助，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 创建、解析、校验 llms.txt 文档并输出错误与警告
- 按规范链接关系发现 Markdown 表示与覆盖页面的 llms.txt
- 将链接文档展开为 XML LLM 上下文或 llms-full.txt
- 支持自定义 fetcher，无 Composer 运行时依赖

## 适用场景

- 为网站或文档集生成结构化的 llms.txt 供 LLM 使用
- 在应用中解析并校验第三方站点的 llms.txt
- 把项目文档展开为 llms-full.txt 或 LLM 上下文文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: Build and consume machine-readable Markdown context for LLMs and AI agents with a focused PHP API and no Composer r
> L19: `llms.txt` is an emerging Markdown-based convention for providing LLMs and AI agents with a concise, structured ove
> L21: `llms-txt-php` gives PHP applications one API for working with that format:

## 星数曲线

```mermaid
xychart-beta
    title "raphaelstolt/llms-txt-php 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-24 33 → 2026-12-23 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `990a21538935` · [字段定义](../../DATASET.md)*
