# ichaima/ClarifAI

⭐ 3 · CSS · 推送 2026-12-06 · [GitHub](https://github.com/ichaima/ClarifAI) · 个人维护

**面向突尼斯行政手续的法语/阿语 RAG 问答助手**

用 RAG 回答突尼斯行政手续问题（办身份证、换护照、注册个体企业等）：多语言嵌入 + ChromaDB 检索 36 个手续条目，按用户身份（学生/受雇/失业者）生成结构化答复（所需文件、步骤、地点、时限、费用），并展示来源与相关性分数；检索不到来源时进入兜底模式并指向官方机构。后端 FastAPI 流式输出（SSE），前端纯 JavaScript，浏览器 Web Speech API 朗读回答。项目自述为教学性质，与行政机构无关，知识库仅覆盖 10 项手续。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 管线：MiniLM 多语言嵌入 + ChromaDB 余弦检索，相似度阈值 0.28
- 来源引用与相关性分数展示，无来源时兜底提示
- 按用户身份画像适配所需文件清单
- SSE 实时流式输出与对话记忆（最近 6 条消息）

## 适用场景

- 查询突尼斯某项行政手续需要哪些文件和步骤
- 按自己的身份（学生/受雇者等）获取个性化材料清单
- 学习 RAG + Prompt Engineering 的完整实现

## 场景标签

`RAG` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L17: Un LLM seul peut inventer des informations sur des procédures locales. ClarifAI utilise donc une approche **RAG (Re
> L53: |LLM|Groq API, LLaMA 3.3 70B Versatile|
> L158: - ClarifAI est un projet pédagogique, **sans lien avec une administration** et sans valeur officielle.

## 星数曲线

```mermaid
xychart-beta
    title "ichaima/ClarifAI 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `dba82d131cc1` · [字段定义](../../DATASET.md)*
