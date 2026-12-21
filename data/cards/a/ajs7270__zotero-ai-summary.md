# ajs7270/zotero-ai-summary

⭐ 19 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ajs7270/zotero-ai-summary) · [官网]( https://github.com/ajs7270/zotero-ai-summary/releases/latest) · 个人维护

**把 AI 阅读论文的产出保存为 Zotero 子笔记的插件与技能**

由一个本地 Zotero 插件和两个 AI-CLI 技能（summary、pinpoint-lesson）组成：插件在 localhost:23119 暴露 HTTP API，技能由 Codex、Claude Code、Gemini CLI、Google Antigravity 调用，从 PDF 抽取证据并生成含图表、数学公式与背景高亮的 Markdown 笔记，注册为对应 Zotero 条目的子笔记。按标题/引用键查找论文需另接 Zotero MCP 服务器，安装器不负责配置该连接；不支持群组文库；插件要求 Zotero 9.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能：速览式 summary 与含数学推导、测验的 pinpoint-lesson
- 笔记保存为 Zotero 子笔记，含图像抽取（pdfimages/pdftoppm）与 KaTeX 数学渲染
- 同一套技能可安装到 Claude Code、Codex、Gemini CLI、Antigravity 四个客户端
- 插件自包含，内嵌 markdown-it 14.x，无需 Web API 凭据

## 适用场景

- 让 AI 助手读完论文后把摘要直接存进我的 Zotero 文库
- 为论文生成带数学推导和自测题的深度学习笔记
- 用不同高亮颜色标注核心论点、局限与结论

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: **AI Summary for Zotero** turns AI-assisted paper reading into structured Zotero child notes. A local Zotero plugin
> L12: It is built for researchers who already use Zotero and want their AI agent's paper-reading output to become durable
> L42: The agent extracts evidence from the PDF, drafts the Markdown note from the selected skill, and sends it to `localh

## 星数曲线

```mermaid
xychart-beta
    title "ajs7270/zotero-ai-summary 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f2c11365e85f` · [字段定义](../../DATASET.md)*
