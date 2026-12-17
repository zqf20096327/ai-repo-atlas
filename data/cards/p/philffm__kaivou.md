# philffm/kaivou

⭐ 26 · JavaScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/philffm/kaivou) · [官网](http://kaivo.byphil.eu/) · 个人维护

**本地或自带密钥的浏览器扩展：总结网页/PDF/YouTube 并管理阅读库**

一个 Manifest V3 浏览器扩展（另提供 Bookmarklet 形式），在侧栏生成网页、PDF 与 YouTube 视频的多语言摘要，支持追问并回跳到原文出处，附带内置 RSS 阅读器、TF-IDF 全文搜索、知识图谱、高亮笔记与阅读统计。模型接入方式为自带 API key（OpenAI/Gemini/Mistral/DeepSeek）或本地 Ollama，页面文本只发给所选提供方；库数据存于浏览器本地。支持发送摘要到 Kindle（经后端代理）或 LocalSend 直传，可用 Nextcloud/WebDAV/S3/本地文件夹做同步备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 种语言摘要，追问答案引用原文出处，不在文中的引文被丢弃
- 支持 OpenAI、Gemini、Mistral、DeepSeek 与本地 Ollama 多提供方
- 内置 RSS 阅读器、设备端全文搜索、知识图谱与阅读分析
- 摘要可发送到 Kindle 或 LocalSend，库可经 Nextcloud/S3/文件夹同步

## 适用场景

- 批量囤积网页后用摘要快速筛选要精读的文章
- 读论文时提取设计、样本与资助信息并生成引用
- 把每日阅读摘要推送到 Kindle 或其他设备
- 在本地设备上私密保存并全文检索自己的阅读库

## 场景标签

`知识库管理` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13:  A free, open-source browser extension that summarizes web pages, PDFs and YouTube videos in 41 languages, with you
> L17: **Kaivou** (formerly *AI Summary Helper*, same extension, same data) turns that pile into a reading habit. It gives

## 星数曲线

```mermaid
xychart-beta
    title "philffm/kaivou 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-12 26 → 2026-12-17 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `6f9ccb6dcc2d` · [字段定义](../../DATASET.md)*
