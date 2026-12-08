# xuhan-rgb/zotero-ai-sidebar

⭐ 36 · TypeScript · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/xuhan-rgb/zotero-ai-sidebar) · 个人维护 · 中文 README

**Zotero 7–10 内的 AI 科研侧边栏插件，边读边问边译**

面向 Zotero 7–10（Windows/Linux/macOS）的插件，在侧边栏提供与当前论文对话、段落提问、@ 引用图表/公式/其他文献、逐句翻译并保存为批注、生成阅读路线与章节概览、导出笔记到 PDF 等功能。提供两种模式：API 模式通过 Anthropic、OpenAI 或 OpenAI 兼容端点调用模型，带工具调用轨迹与来源链接；WEB 模式经本地 Web Agent（Node.js 20+ 与 Chrome/Edge/Firefox）驱动 ChatGPT、DeepSeek、ChatGLM、Z.ai、Kimi 等网站。插件经 GitHub Releases 的 .xpi 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 与 WEB 双模式：API key 端点或本地 Web Agent 驱动 AI 网站
- @ 附加图表、表格、公式与多文献，支持跨文献对比提问
- 逐句翻译保存为批注，全文解析可用 arXiv LaTeX 源或 MinerU 解析的 PDF
- WebDAV 同步、JSON 备份、浮动桌面工作区与多聊天并行

## 适用场景

- 读论文时向 AI 提问并把有用回答存入 Zotero 笔记
- 边读边翻译句子并保存为批注
- 在一个问题中引用多篇文献做对比分析

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: An AI research assistant inside Zotero. Discuss papers using PDF text, arXiv LaTeX sources, annotations, and images;
> L12: - **API and WEB modes** — use Anthropic, OpenAI, or an OpenAI-compatible endpoint, or chat through ChatGPT, DeepSee
> L25: The plugin manifest targets **Zotero 7–10** on Windows, Linux, and macOS.

## 星数曲线

```mermaid
xychart-beta
    title "xuhan-rgb/zotero-ai-sidebar 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-12-08"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-08 35 → 2026-12-08 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c2b3b5e3eb3b` · [字段定义](../../DATASET.md)*
