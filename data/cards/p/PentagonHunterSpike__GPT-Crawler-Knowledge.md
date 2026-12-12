# PentagonHunterSpike/GPT-Crawler-Knowledge

⭐ 116 · 推送 2026-12-09 · [GitHub](https://github.com/PentagonHunterSpike/GPT-Crawler-Knowledge) · 组织维护

**为构建自定义 GPT 抓取网站生成知识文件的爬虫**

一个 Node.js 爬虫工具：从配置的起始 URL 和匹配模式抓取一个或多个网站内容，按 CSS 选择器提取文本，生成供自定义 GPT 或 OpenAI Assistants 上传使用的知识文件（默认 output.json），支持 maxFileSize/maxTokens 控制输出大小与切分。提供三种运行方式：本地 Node.js（16+）、Docker 容器，以及内置 Express API 服务器（默认端口 3000，POST /crawl，附 Swagger 文档）。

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

- 抓取 URL 并生成可上传至自定义 GPT/Assistants 的知识文件
- 三种运行方式：本地 Node.js、Docker、Express API 服务器
- config.ts 可配置起始 URL、匹配模式、选择器、页数与文件大小上限

## 适用场景

- 把产品文档抓取成知识文件，给自定义 GPT 回答集成问题
- 通过 API 服务把爬取流程集成到自动化流程中
- 将网站内容整理为 Assistants 知识库上传文件

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: GPT Crawler crawls website content from one or more URLs and generates knowledge files for people building custom GP
> L21: You need Node.js 16 or later to run locally.
> L72: For containerized execution, configure `config.ts` in the `containerapp` directory. Its `outputFileName` is configu

## 星数曲线

```mermaid
xychart-beta
    title "PentagonHunterSpike/GPT-Crawler-Knowledge 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 115 --> 117
    line [116, 116]
```

2026-12-10 116 → 2026-12-12 116（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b27106b5decd` · [字段定义](../../DATASET.md)*
