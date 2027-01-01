# DeepL/deepl-cli

⭐ 59 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DeepL/deepl-cli) · [官网](https://www.deepl.com) · 组织维护

**面向开发者的命令行工具：调用 DeepL API 做翻译与写作改进**

DeepL 官方发布的 TypeScript 命令行工具，封装 Translate、Write 和 Voice 三个 API：支持文本与文件翻译（含 PDF/DOCX/PPTX/XLSX 等文档格式并保留排版）、i18n 结构化文件增量同步、语法风格改写、WebSocket 实时语音翻译（Pro/Enterprise）。带本地 SQLite 缓存、术语表、翻译记忆、批量并行处理、watch 模式与 Git hooks/CI 集成。需要 DeepL API key，按 API 计费字符计成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 翻译、写作增强、语音翻译三类 DeepL API 的命令行封装
- 12 种 i18n 格式解析的增量同步（deepl sync）
- 本地 SQLite 缓存避免重复 API 调用，术语表与翻译记忆管理
- 批量并行翻译与 CI/CD、Git hooks 集成

## 适用场景

- 在终端里快速翻译文本和文档文件
- 持续同步项目中的 i18n 语言文件
- 在 CI 流水线中自动化翻译与本地化任务
- 用术语表和翻译记忆保持译文一致

## 场景标签

 · 领域:翻译/本地化工具

## 证据(README 行号)

> L7: **DeepL CLI** is a comprehensive, developer-friendly command-line tool that integrates DeepL's powerful translation 
> L11: - **🌍 Translation** - High-quality translation using DeepL's next-gen LLM
> L14: - **🎙️ Voice Translation (Pro/Enterprise)** - Real-time speech translation via WebSocket streaming (Voice API)

## 星数曲线

```mermaid
xychart-beta
    title "DeepL/deepl-cli 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2027-01-01"]
    y-axis "stars" 54 --> 60
    line [55, 56, 57, 58, 59, 59]
```

2026-12-03 55 → 2027-01-01 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d06b5fc40a53` · [字段定义](../../DATASET.md)*
