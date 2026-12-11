# all11250/zotero-selection-translator

⭐ 3 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/all11250/zotero-selection-translator) · 个人维护 · 中文 README

**给 Zotero 7+ 用户的 PDF/EPUB 划词翻译插件，多引擎含 AI**

面向 Zotero 7+ 阅读器的划词翻译插件：选中 PDF/EPUB 文字后在选区下方显示译文卡片，可高亮/划线并将完整译文写入标注评论。支持传统翻译渠道（DeepL 网页版/API、Google、MyMemory、百度、Microsoft、LibreTranslate）与 AI 渠道（OpenAI 兼容、DeepSeek、Anthropic、Gemini），并含单词词典模式、跨页连续翻译、置顶卡片、14 个可自定义快捷键、五种主题。默认不调用任何翻译服务，需用户主动选择渠道；缓存仅存内存。个人使用定位，禁止违反第三方服务条款的用途。安装方式为 Releases 下载 .xpi 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即译并可将完整译文写入 Zotero 标注评论
- 多翻译引擎 + AI 渠道（OpenAI 兼容/DeepSeek/Anthropic/Gemini），默认不调用任何服务
- 跨页跨段连续翻译：合并原文重新翻译而非拼接单句
- 单词词典卡片：音标、发音、词性、中英文释义，支持必应/有道/牛津/Free Dictionary/AI 词典

## 适用场景

- 在 Zotero 里读英文文献时划词翻译并保存译文标注
- 整段跨页文献的连续合并翻译
- 查英文单词的音标、词性与中文释义
- 用自有 AI API Key 做学术术语上下文的翻译

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: 一个面向 Zotero 7+ 的 PDF/EPUB 划词翻译插件。在阅读器里选中文字，翻译面板会直接出现在选区下方；可以一键高亮/划线，并把译文写入标注评论。**为避开默认使用非官方接口带来的利益冲突，插件默认不调用任何翻译服务，首
> L83: - **AI 翻译**：支持 OpenAI 兼容接口（OpenAI、通义千问、Kimi、硅基流动、Ollama、LM Studio 等）、DeepSeek 专属接口、Anthropic Claude、Google Gemini。

## 星数曲线

```mermaid
xychart-beta
    title "all11250/zotero-selection-translator 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e30c9dacc4b6` · [字段定义](../../DATASET.md)*
