# PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge

⭐ 73 · 推送 2026-12-22 · [GitHub](https://github.com/PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge) · 个人维护

**抓取网站文本生成知识文件，供上传至自定义 GPT**

一个 Node.js 爬虫工具，按起始 URL、链接匹配模式与 CSS 选择器抓取一个或多个网站的内容，汇总为 output.json 知识文件，用于上传到 ChatGPT 自定义 GPT 或 OpenAI Assistants。支持配置页面数量、文件大小与 token 上限；提供 Docker 容器运行方式与 Express API 服务（默认端口 3000，含 Swagger 文档）。需要 Node.js 16 或更高版本；上传到自定义 GPT 可能需要付费 ChatGPT 计划。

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

- 按 URL 模式与选择器抓取站点文本并生成 output.json
- 支持 maxFileSize/maxTokens 拆分或压缩输出以符合上传限制
- 提供 Docker 容器与 Express API（/crawl 接口、Swagger 文档）两种运行方式
- 支持 sitemap 替代起始 URL 下载页面

## 适用场景

- 把产品文档抓取为知识文件供自定义 GPT 使用
- 为 API 接入的 OpenAI Assistant 准备知识库上传文件
- 批量收集指定站点内容并控制输出文件大小

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: GPT Crawler collects content from one or more website URLs into knowledge files. Use it to prepare website documenta
> L95: 3. Under **Knowledge**, upload the generated file.
> L104: For API access, open the OpenAI Assistants page, select **+ Create**, and upload the generated file. Consult the O

## 星数曲线

```mermaid
xychart-beta
    title "PolygonSwordsmanKink/GPT-Crawler-Site-Knowledge 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 67 --> 147
    line [116, 117, 141, 77, 75, 73, 73]
```

2026-12-10 116 → 2027-01-02 73（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `93d2ced8cb34` · [字段定义](../../DATASET.md)*
