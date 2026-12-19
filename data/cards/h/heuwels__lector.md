# heuwels/lector

⭐ 67 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**语言学习阅读器：EPUB/YouTube 点词翻译、完形 SRS 与 Anki 同步**

以阅读为核心的语言学习工具：导入 EPUB、Markdown、网页文章、粘贴文本、YouTube 字幕或播客，逐词标注 new/learning/known 状态，点词获取翻译并保存词汇，通过频率排序的完形填空做间隔重复练习。本地词典覆盖常见词且无需 API key；稀有词查询、短语翻译与语法导师可选用 Anthropic/OpenAI 兼容云模型或捆绑的 Ollama 本地服务。支持与 Anki 双向同步（Lector Sync 插件或 AnkiConnect）、离线阅读、TTS、MCP 助手接入；数据存于单个 SQLite 文件。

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

- EPUB/网页/YouTube 字幕导入，逐词状态跟踪与点词翻译
- 完形填空间隔重复练习与 Anki 双向同步（beta）
- 本地词典无需 API key，可选 Ollama 本地模型或云模型
- MCP 端点：AI 助手可按用户词汇水平生成课文并存为课程

## 适用场景

- 沉浸式阅读外语文本并积累生词
- 用完形填空和间隔重复巩固词汇
- 把 YouTube/播客内容转成带时间戳的学习课程
- 自托管一个数据仅在本地 SQLite 的学习工具

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L7: Import the text that you want to read. Tap a word for a translation. Save it.
> L18: A local dictionary covers common words with no API key.
> L182: The app runs with no API keys. Claude is only required for rare words, phrase translation, and the tutor.

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 57 --> 67
    line [58, 60, 61, 62, 64, 65, 64, 65, 66]
```

2026-11-20 58 → 2026-12-19 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5fd898821210` · [字段定义](../../DATASET.md)*
