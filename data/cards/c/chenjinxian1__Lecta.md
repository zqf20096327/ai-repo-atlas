# chenjinxian1/Lecta

⭐ 6 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/chenjinxian1/Lecta) · 个人维护 · 中文 README

**面向英语学习学生的课件精读工具：AI 笔记+查词+间隔复习**

Lecta 把 .pptx/.ppt/.pdf 课件渲染为阅读页，为每页幻灯片生成 AI 笔记（摘要、要点、关键术语、考点提示），点击任意单词弹出释义、英式 IPA 与音频，并配套测验、生词本与间隔重复复习（1→60 天间隔），按课程组织。AI 生成不强制 API key：可通过网页聊天复制粘贴提示词、由 Claude Code/Codex 等 AI 助手在本目录内代为执行，或使用 Claude 订阅/Anthropic SDK、OpenAI 及 OpenAI 兼容端点。需 Python 3.10+，完全本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每页幻灯片一张 AI 笔记卡：一行摘要、要点、关键术语、考点提示
- 单词级对齐的隐形文本层，点击查词含英式 IPA 与音频
- 生词本记录每个词的来源幻灯片与原句，支持间隔重复与 CSV 导出
- 四种 AI 模式：网页聊天、Claude Code、API key、离线大纲

## 适用场景

- 把英语授课的课件逐页精读并生成中文讲解笔记
- 从课件和测验中积累生词并做间隔重复复习
- 导入 arXiv 论文 PDF 逐句翻译并让 AI 讲解方法章节

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: **Lecta** turns lecture slides into a study page: the slide on the left, an AI-written explanation for that slide o
> L24: |🔑 **Uses the AI you already have**|No API key needed. Use ChatGPT, Claude or Kimi in the browser (Lecta writes the
> L124: |**Web chat** (default)|Any chatbot account: ChatGPT, Claude, Kimi, DeepSeek, Qwen…|Most people, no API key|

## 星数曲线

```mermaid
xychart-beta
    title "chenjinxian1/Lecta 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-15", "2026-12-24"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-11-27 4 → 2026-12-24 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-27 · 置信度 high · 依据 README sha `d2822606f7fc` · [字段定义](../../DATASET.md)*
