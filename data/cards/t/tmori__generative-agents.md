# tmori/generative-agents

⭐ 19 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tmori/generative-agents) · 个人维护 · 中文 README

**多文档问答实验项目：反复检索文档并反思生成答案**

围绕文档问答的三种方案（合并查询/逐个查询/知识提取反思），仓库重点实验 Plan C：从文档中提取知识/概念形成反思数据，结合规划数据生成答案，并给出三种方案的利弊讨论。新版 Applaud 流水线以 Codex 或 Claude Code 等 CLI 编码代理作为语言模型后端，通过订阅账号调用，生成带证据引用与来源文档链接的反思图（离线可用的自包含 HTML）。另提供无需 AI 调用的知识库检查/索引/可视化工具 kb。旧版基于 OpenAI API 与 LangChain 的路径为遗留功能，需显式设置环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Plan C 反思机制：提取 Term/KnownInfos/Relations 与事实引文（含行号区间）
- Applaud 流水线可用 Codex 或 Claude Code CLI 作为后端
- 反思图输出为自包含离线 HTML，链接证据、精确引文与来源文档
- tools/kb 检查、索引与可视化知识库数据，不调用 AI

## 适用场景

- 对一批 PDF/CSV/PPTX 等文档提问并要求给出有出处的回答
- 跨多份文档做整合理解式问答
- 浏览和核验反思图中的引文与来源

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L99: There are 3 Plans to answer the question for multiple documents using LLM.
> L148: * You can input multiple existing documents
> L5: Applaud's original planning, document QA, reflection and evaluation pipeline can

## 星数曲线

```mermaid
xychart-beta
    title "tmori/generative-agents 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-21 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f37844dbcc9a` · [字段定义](../../DATASET.md)*
