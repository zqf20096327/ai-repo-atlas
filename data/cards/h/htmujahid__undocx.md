# htmujahid/undocx

⭐ 11 · TypeScript · 推送 2026-11-28 · [GitHub](https://github.com/htmujahid/undocx) · [官网](https://undocx.app) · 个人维护

**面向写作者：从自己的素材生成草稿的 AI 文档编辑器**

基于 Next.js 与 Lexical 富文本编辑器的文档写作应用：用户给出简报、回答追问、可选大纲后，AI 依据写作者画像、文风样本、规则集与上传来源（PDF/Word/文本/Markdown/CSV）生成带引用的首稿；逐段重写、区块再生、变体对比均显示 diff 且可一步撤销，锁定段落不会被 AI 改动。含来源声明核查（Claims check）、跨文档引用式问答、多格式导出与版本管理。免费档每月约 2 篇辅助文档，Pro 为付费档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草稿基于用户来源生成并带引用，声明核查标记无来源支撑的表述
- 逐段重写/再生/变体对比，每次改动有 diff 与一步撤销，支持段落锁定
- 跨文档问答仅从已索引段落作答并逐条引用，无来源则明示
- 导出 Word/OpenDocument/PDF/Markdown/HTML/JSON，引用转为脚注或参考文献

## 适用场景

- 撰写提案、报告、政策文件时从自己的资料生成初稿
- 让 AI 学习自己的文风后保持一致的输出
- 对自己的全部文档做带引用的检索问答
- 按拼写变体与禁用词等内部规范校对草稿

## 场景标签

`AI 写作` `文档问答` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L3: **AI writes it, you steer it.** Undocx is a minimal document editor where AI drafts from your brief and you reshape 
> L16: 4. **Get a first draft.** Written from your brief, answers, voice, rules and sources, with citations.
> L52: Search everything you have written in one place and get an answer with a citation for each claim. Undocx finds the 

## 星数曲线

```mermaid
xychart-beta
    title "htmujahid/undocx 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-11-29 11 → 2026-12-11 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `405a5143c7c8` · [字段定义](../../DATASET.md)*
