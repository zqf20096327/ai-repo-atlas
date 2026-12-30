# philffm/kaivou

⭐ 26 · JavaScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/philffm/kaivou) · [官网](http://kaivo.byphil.eu/) · 个人维护

**浏览器阅读助手：本地或自有 AI 密钥总结网页/PDF/YouTube**

开源浏览器扩展（另有 Bookmarklet 形态），在侧边栏总结网页、PDF 与 YouTube 视频，支持 41 种总结语言；可携带自有 API 密钥（OpenAI/Gemini/Mistral/DeepSeek）或用 Ollama 本地模型运行，无需账号。内置 RSS 阅读器、追问对话（答案引用原文段落）、高亮与笔记、设备端全文搜索与知识图谱、研究模式（识别科学论文并从 DOI 注册库构建引用）。书库存储在浏览器本地，可经 Nextcloud/WebDAV/S3/文件夹同步备份，摘要可推送 Kindle 或 LocalSend。AGPL-3.0，商业使用可另行授权。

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

- 总结网页/PDF/YouTube，支持 41 种语言与 14 种界面语言
- BYOK（OpenAI/Gemini/Mistral/DeepSeek）或 Ollama 本地模型，无需账号
- 设备端全文搜索、知识图谱与阅读统计
- 经 Nextcloud/WebDAV/S3/本地文件夹自托管同步，支持 Kindle/LocalSend/Obsidian 导出

## 适用场景

- 用自有密钥或本地模型总结长文与论文要点
- 管理读不完的标签页并归档为可搜索书库
- 通过 RSS 跟踪站点并生成每日简报
- 把精选文章推送 Kindle 或本地设备稍后阅读

## 场景标签

`知识库管理` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13:  A free, open-source browser extension that summarizes web pages, PDFs and YouTube videos in 41 languages, with you
> L17: **Kaivou** (formerly *AI Summary Helper*, same extension, same data) turns that pile into a reading habit. It gives
> L50: - **Summaries of pages, PDFs and YouTube videos.** With your model: the byphil Cloud gives you access to most LLMs 

## 星数曲线

```mermaid
xychart-beta
    title "philffm/kaivou 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-30"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-12 26 → 2026-12-30 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b9272d50de7c` · [字段定义](../../DATASET.md)*
