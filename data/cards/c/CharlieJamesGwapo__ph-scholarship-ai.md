# CharlieJamesGwapo/ph-scholarship-ai

⭐ 5 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/CharlieJamesGwapo/ph-scholarship-ai) · [官网](https://ph-scholarship-ai.vercel.app) · 个人维护

**菲律宾学生用英文/Taglish 提问获取奖学金信息的 RAG 问答应用**

一个面向菲律宾学生的检索增强生成问答应用：对 35 个经人工核验的奖学金项目做检索，检索结果交给 LLM，LLM 仅基于这些匹配内容回答并逐条标注 [1][2] 引用，无匹配时明确说明而不编造。检索使用 MiniSearch 关键词模糊匹配、Taglish 同义词映射与教育阶段过滤；数据存于 JSON 文件，无需数据库，可在 Vercel hobby 计划免费运行。默认使用 Gemini 免费层，可经 Vercel AI Gateway 配置多模型回退；无 API key 时应用仍能返回匹配列表与链接（无 AI 摘要）。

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

- 每条回答均标注 [1][2] 引用官方链接，无匹配时明确说明
- MiniSearch 模糊匹配 + Taglish 同义词映射 + 阶段过滤的检索机制
- 无需数据库，数据集内存检索，可运行于 Vercel hobby 计划
- AI_MODEL 支持逗号分隔多模型回退列表

## 适用场景

- 作为大学新生，用 Taglish 询问自己能申请哪些奖学金
- 查找奖学金时获取官方页面链接以便核实
- 作为贡献者按官方来源要求补充或修正奖学金条目

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9: Iskolar AI is a small retrieval-augmented generation (RAG) app. It searches a hand-checked list of Philippine schola
> L27: - **Model:** Gemini (free tier) by default, or any model through Vercel AI Gateway. Set `AI_MODEL` to a comma-separ

## 星数曲线

```mermaid
xychart-beta
    title "CharlieJamesGwapo/ph-scholarship-ai 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-06 5 → 2026-12-07 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8f3bf92f097e` · [字段定义](../../DATASET.md)*
