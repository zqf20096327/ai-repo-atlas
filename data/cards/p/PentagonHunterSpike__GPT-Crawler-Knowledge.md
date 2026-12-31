# PentagonHunterSpike/GPT-Crawler-Knowledge

⭐ 73 · 推送 2026-12-22 · [GitHub](https://github.com/PentagonHunterSpike/GPT-Crawler-Knowledge) · 组织维护

**爬取网站内容生成知识文件，供构建 custom GPT 与助手**

从指定的一个或多个 URL 出发爬取网页内容，按 config.ts 中的起始 URL、链接匹配模式、内容选择器、页数/文件大小/Token 上限等配置，将文本汇总为 output.json 知识文件。运行方式包括本地 Node.js（16+）、Docker 容器，以及内置的 Express API 服务器（默认 3000 端口，POST /crawl 接收配置 JSON，附 Swagger 文档）。生成文件可上传到 ChatGPT 的自定义 GPT 或 OpenAI Assistants 作为知识源；创建或使用 custom GPT 可能需要付费 ChatGPT 计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持配置 URL 匹配、选择器、页数、文件大小与 Token 上限
- 三种运行方式：本地 Node.js、Docker 容器、Express API 服务器
- 生成文件可直接上传到 ChatGPT custom GPT 或 OpenAI Assistants
- 文件过大时可按 maxFileSize 拆分或 maxTokens 压缩输出

## 适用场景

- 把产品文档爬取为知识文件供 custom GPT 回答集成问题
- 通过 API 服务器将爬取流程集成到自动化流水线
- 为 OpenAI Assistants 构建基于自有网站内容的知识库

## 场景标签

`网页抓取` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L9: GPT Crawler crawls website content from one or more URLs and generates knowledge files for people building custom GP
> L88: For a shareable UI, upload the generated file as knowledge:

## 星数曲线

```mermaid
xychart-beta
    title "PentagonHunterSpike/GPT-Crawler-Knowledge 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 69 --> 120
    line [116, 75, 73, 73]
```

2026-12-10 116 → 2026-12-31 73（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6e398ec8a18f` · [字段定义](../../DATASET.md)*
