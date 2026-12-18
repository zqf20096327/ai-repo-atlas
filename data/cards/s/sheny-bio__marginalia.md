# sheny-bio/marginalia

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/sheny-bio/marginalia) · 个人维护 · 中文 README

**给 Zotero 加 AI 聊天的插件：与论文对话、划词翻译**

嵌入 Zotero PDF 阅读器的插件：选中段落可一键翻译为中文，可将多段引文作为上下文提问，还可关联文献集合比较多篇论文的方法。聊天记录按论文本地存储，可导出 Markdown 或保存为 Zotero 子笔记（可选 AI 摘要）。用户需自备支持 OpenAI Chat Completions 与 tool calling 的 API 端点、key 和模型名；长文默认最多发送前 50,000 字符提取文本，历史默认保留 20 轮。支持视觉模型查看图表。安装方式为下载 XPI 文件后在 Zotero 中手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词翻译、引用原文提问、跨文献集合比较研究方法
- 兼容任何支持 OpenAI Chat Completions 与 tool calling 的 provider
- 聊天历史按论文本地存储，可导出 Markdown 或存为 Zotero 子笔记
- 视觉模式下可发送页面图片以提问具体图表

## 适用场景

- 在 Zotero 读论文时划词翻译英文段落
- 针对论文具体论据向 AI 提问并核对原文出处
- 比较多篇论文的研究方法差异
- 把阅读问答导出为笔记留存

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: 在 Zotero 里读论文、划词翻译、引用原文提问，还可以关联文献集合，比较多篇论文的研究方法。
> L12: Marginalia brings AI chat into Zotero’s PDF reader. Select a passage to translate it into Chinese, quote several pa
> L21: 2. Open **Settings → Marginalia**. Enter your API URL, API key and model name. Choose a provider that supports Open

## 星数曲线

```mermaid
xychart-beta
    title "sheny-bio/marginalia 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-16 20 → 2026-12-18 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `38c6798e70f1` · [字段定义](../../DATASET.md)*
