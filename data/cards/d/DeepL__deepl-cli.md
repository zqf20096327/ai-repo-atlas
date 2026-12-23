# DeepL/deepl-cli

⭐ 59 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DeepL/deepl-cli) · [官网](https://www.deepl.com) · 组织维护

**面向开发者的命令行工具：调用 DeepL API 做翻译与写作润色**

DeepL 官方的 TypeScript 命令行客户端，封装 DeepL 翻译、Write 与 Voice API。功能覆盖文本/文件/文档（PDF、DOCX、PPTX、XLSX 等）翻译、语法与风格改写、拼写纠正、WebSocket 实时语音翻译、i18n 文件增量同步（11 种格式解析器）、术语表与翻译记忆管理、本地 SQLite 缓存与成本统计。使用前需注册 DeepL API 账号并配置密钥；文档翻译在 DeepL 服务器异步执行。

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

- 文本/文件/文档多模式翻译，保留代码块、变量与版式
- deepl sync 增量同步 i18n 文件，支持 11 种格式解析器
- 本地 SQLite 缓存与每批最多 50 条文本的请求合并
- 术语表、翻译记忆、风格规则与 Git hooks/CI 集成

## 适用场景

- 在 CI/CD 流水线中批量翻译文档与本地化文件
- 翻译 PDF、DOCX 等文档并保留原始排版
- 用 Write API 对文本做语法与风格改写
- 管理软件项目的多语言 i18n 词条同步

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: **DeepL CLI** is a comprehensive, developer-friendly command-line tool that integrates DeepL's powerful translation 
> L12: - **🌍 Translation** - High-quality translation using DeepL's next-gen LLM
> L15: - **🎙️ Voice Translation (Pro/Enterprise)** - Real-time speech translation via WebSocket streaming (Voice API)

## 星数曲线

```mermaid
xychart-beta
    title "DeepL/deepl-cli 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 53 --> 60
    line [55, 54, 55, 56, 57, 58, 59, 59]
```

2026-11-24 55 → 2026-12-23 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0c5245a7ee49` · [字段定义](../../DATASET.md)*
