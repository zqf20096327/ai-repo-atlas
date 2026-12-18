# heuwels/lector

⭐ 66 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**语言学习阅读器：EPUB/YouTube 点词翻译、完形 SRS 与 Anki 同步**

自托管的语言学习阅读工具：导入 EPUB、Markdown、网页文章、YouTube 字幕或播客，点词查询翻译并保存生词，按词频排序做完形填空的间隔重复练习，并通过 AnkiConnect 或专用插件与 Anki 双向同步（beta）。本地词典覆盖常见词、无需 API key；生僻词查询与导师/日志功能可选用本地 Ollama 或 Anthropic/OpenAI 云端模型。单 Docker Compose 部署，数据存于单个 SQLite 文件，提供 27 种语言包，支持 PWA 离线阅读；另有付费托管版，自托管免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EPUB/网页/YouTube/播客导入，逐词标记 new/learning/known 状态
- 本地词典零 API key 运行，生僻词走可选 LLM 查询（Ollama 或 Anthropic/OpenAI）
- 完形填空 SRS 练习与 Anki 双向同步（AnkiConnect 或 Lector Sync 插件）
- MCP 端点：AI 助手可读取词汇量并按水平生成课文存为课程

## 适用场景

- 阅读外文 EPUB 或 YouTube 内容时点词积累生词
- 用完形填空和 Anki 卡片做间隔重复复习
- 自托管一个数据仅存 SQLite 的私人语言学习库
- 在无网络环境下继续阅读已缓存课程并离线记录生词

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L18: A local dictionary covers common words with no API key.
> L182: The app runs with no API keys. Claude is only required for rare words, phrase translation, and the tutor.

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 55 --> 66
    line [56, 58, 60, 61, 62, 64, 65, 64, 65, 65]
```

2026-11-19 56 → 2026-12-18 65（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `94c771565b3e` · [字段定义](../../DATASET.md)*
