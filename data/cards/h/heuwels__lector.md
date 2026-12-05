# heuwels/lector

⭐ 64 · TypeScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**自托管语言学习阅读器：EPUB/YouTube 点词翻译、完形 SRS、Anki 同步**

开源语言学习阅读器，定位为 LingQ 和 Clozemaster 的开源替代。用户导入 EPUB、Markdown、网页文章、YouTube 字幕、播客转录等文本，点词翻译并保存生词，通过按频率排序的完形填空做间隔重复练习，可与 Anki 双向同步。数据存于单个 SQLite 文件；本地词典覆盖常见词无需 API key，生词与语法导师可选 Anthropic 云模型或捆绑的 Ollama 本地模型。Docker Compose 一键自托管免费，另有 $5/月起的托管云版。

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

- 支持 EPUB、Markdown、网页、YouTube 字幕、播客转录五种文本来源
- 本地词典覆盖常见词，无 API key 也可运行
- 可选捆绑 Ollama 本地模型或 Anthropic 云模型处理生词与导师
- Anki 双向同步（AnkiConnect 或 Lector Sync 附加组件）

## 适用场景

- 阅读外语书籍和文章时点词查询并积累生词
- 用完形填空做间隔重复记忆练习
- 把学习词卡同步到 Anki 复习
- 自托管一套不依赖云账号的语言学习数据

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L83: - **Tutor and journal.** Ask grammar questions in plain language. Write in the target language. The tutor returns c
> L157: |`LLM_PROVIDER`|`anthropic` (default) or an OpenAI-compatible backend.|

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05"]
    y-axis "stars" 44 --> 65
    line [46, 45, 48, 49, 52, 53, 54, 55, 56, 58, 60, 61, 62, 64, 64]
```

2026-11-02 46 → 2026-12-05 64（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `26ab843b4f59` · [字段定义](../../DATASET.md)*
