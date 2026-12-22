# PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge

⭐ 141 · 推送 2026-12-09 · [GitHub](https://github.com/PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge) · 组织维护

**爬取网站文本生成知识文件，供自定义 GPT 使用**

一个 Node.js 爬虫工具，按配置的起始 URL、链接匹配模式与 CSS 选择器抓取一个或多个网站的文本内容，生成 JSON 格式的知识文件。输出文件可上传到 ChatGPT 的自定义 GPT（Knowledge 区）或通过 OpenAI Assistants 页面上传到 API 访问的助手。提供本地运行、Docker 容器执行与 Express API（/crawl 端点、Swagger 文档）三种方式，并支持按文件大小或 token 上限拆分输出。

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

- 按 URL/match/selector 配置爬取范围与采集内容
- 生成 output.json 知识文件，支持 maxFileSize/maxTokens 拆分
- 提供 Express API（POST /crawl）与 Swagger 文档
- 支持 Docker 容器执行

## 适用场景

- 把产品文档爬取后做成基于文档答疑的自定义 GPT
- 为 OpenAI 助手准备 API 可上传的知识文件
- 通过 API 服务把爬取流程集成到自动化流程中

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: GPT Crawler collects content from one or more website URLs into knowledge files. Use it to prepare website documenta
> L83: - POST a configuration JSON body to `/crawl` to run a crawl.

## 星数曲线

```mermaid
xychart-beta
    title "PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-21", "2026-12-22"]
    y-axis "stars" 114 --> 143
    line [116, 117, 141, 141]
```

2026-12-10 116 → 2026-12-22 141（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `712475cd7767` · [字段定义](../../DATASET.md)*
