# NoEdgeAI/Doc2XAPITranslate

⭐ 137 · Python · 推送 2026-12-08 · [GitHub](https://github.com/NoEdgeAI/Doc2XAPITranslate) · 个人维护 · 中文 README

**将英文 PDF/Markdown 文档翻译为中文 Markdown/Word 的桌面翻译工具**

面向需要阅读英文论文/文档的用户：PDF 先经 Doc2X 转换为 Markdown，再调用所选翻译器完成翻译，输出保留公式/表格/图片格式的 Markdown 或 Word 文件。内置 DeepSeek、OpenAI（可自定义 URL）、Ollama、Google 翻译、DeepL、DeepLX 六种翻译器，支持多线程与自定义提示词（含 {{text}}/{{dest}} 等变量）；翻译前将公式替换为 emoji 以保证任意翻译器下的公式还原。提供 GUI 与 CLI 两种运行方式。当前不支持保留排版翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 DeepSeek/OpenAI/Ollama/Google/DeepL/DeepLX 六种翻译器，支持多线程翻译
- 公式先替换为 emoji 再翻译后还原，任意翻译器均可保留公式
- 支持自定义提示词（含上下文与目标语言变量）与自定义翻译器函数
- 提供 GUI 与 CLI 两种运行方式

## 适用场景

- 把英文论文 PDF 翻译成中文 Markdown/Word
- 用本地 Ollama 模型离线翻译文档
- 以自定义提示词控制翻译风格与术语

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: 快速将Makdown文档或PDF文档(由Doc2X进行转换)翻译为Markdown/Word，同时保留原有公式/表格/图片格式。
> L12: 内置支持多种翻译器，支持多线程翻译：

## 星数曲线

```mermaid
xychart-beta
    title "NoEdgeAI/Doc2XAPITranslate 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 136 --> 138
    line [137, 137]
```

2026-12-10 137 → 2026-12-12 137（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0fa0ba685e9b` · [字段定义](../../DATASET.md)*
