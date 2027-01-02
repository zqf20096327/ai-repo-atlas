# Hipst3rMusic/obsidian-third-mind-reader

⭐ 156 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Hipst3rMusic/obsidian-third-mind-reader) · 个人维护

**Obsidian 的 EPUB/PDF 阅读器插件：标注入 vault，AI 可选**

以 Obsidian 插件形式提供的电子书与 PDF 阅读器：书籍以标签页打开，支持双页/单页排版、章节首字装饰、全书搜索、进度记忆与书签；选中文字唤出 Gloss 工具栏做标注，每条高亮写入 vault 内的伴生 markdown 笔记并以 wikilink 回链。AI 为可选项：配置 provider 后出现 Exclaim/Explain/Examine/Enquiry 四种对话模式，未配置则运行无 AI 的 Lite 模式。支持本地（Ollama/LM Studio）与云端 provider，桌面与移动端可用，仅支持无 DRM 书籍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 高亮与标注直接写入 vault 内普通 markdown 伴生笔记，卸载插件后仍可读
- Gloss 工具栏五种模式，默认四种为 AI 对话，可自定义提示词与图标
- 支持 Ollama/LM Studio 本地推理与 Anthropic/OpenAI/Gemini/OpenRouter 云端
- 移动端延迟 AI：手机上提问留待桌面本地模型自动回答

## 适用场景

- 在 Obsidian 中读 EPUB/PDF 并把批注沉淀为可检索的笔记
- 不用 AI 时把插件当纯高亮与笔记工具（Lite 模式）
- 本地模型离线读书问答，数据不出本机
- 把 PDF 里 Preview/Acrobat 已有的高亮批量导入为 Obsidian 标注

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: An opinionated E-book &amp; PDF reader for Obsidian. Books open as tabs like anything else in your vault, designed t
> L54: **If you don't want AI anywhere near your reading, you don't have to have it.** AI is off until you add a provider,

## 星数曲线

```mermaid
xychart-beta
    title "Hipst3rMusic/obsidian-third-mind-reader 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 126 --> 158
    line [128, 130, 129, 131, 133, 134, 135, 156, 156]
```

2026-12-04 128 → 2027-01-02 156（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9aa76c72e379` · [字段定义](../../DATASET.md)*
