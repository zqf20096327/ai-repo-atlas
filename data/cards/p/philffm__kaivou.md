# philffm/kaivou

⭐ 26 · JavaScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/philffm/kaivou) · [官网](http://kaivo.byphil.eu/) · 个人维护

**浏览器扩展阅读助手：本地或自有 API key 总结网页/PDF/YouTube**

开源浏览器扩展（另有 bookmarklet 形态），在侧边栏对网页、PDF 与 YouTube 视频生成 41 种语言的总结，支持追问且答案引用原文位置。用户自带 OpenAI/Gemini/Mistral/DeepSeek key 或本地 Ollama 模型，页面文本仅发送给所选 provider。内置 RSS 阅读器、设备端全文检索、知识图谱、高亮笔记、科学论文研究模式，可经 byphil 后端发送 digest 到 Kindle 或经 LocalSend 直连传送到其他设备。库数据留在浏览器，可同步到自有 Nextcloud/WebDAV/S3/文件夹。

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

- 网页/PDF/YouTube 总结支持 41 种语言，追问答案引用原文段落
- BYOK（OpenAI/Gemini/Mistral/DeepSeek）或本地 Ollama 运行
- 设备端 RSS 阅读器、TF-IDF 全文检索与知识图谱
- 发送 digest 到 Kindle（经后端）或 LocalSend（P2P 直连）

## 适用场景

- 批量打开待读文章后快速总结并归档
- 阅读论文时提取设计、样本与资助信息并生成引用
- 把每日精选摘要推送到 Kindle 离线阅读
- 不希望页面文本离开本机时用本地模型总结

## 场景标签

`知识库管理` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13:  A free, open-source browser extension that summarizes web pages, PDFs and YouTube videos in 41 languages, with you
> L17: **Kaivou** (formerly *AI Summary Helper*, same extension, same data) turns that pile into a reading habit. It gives

## 星数曲线

```mermaid
xychart-beta
    title "philffm/kaivou 星数(近 2 点)"
    x-axis ["2026-12-12", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-12 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `66e536f9c18b` · [字段定义](../../DATASET.md)*
