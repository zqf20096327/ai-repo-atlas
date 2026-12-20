# Open330/kiwimu

⭐ 29 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Open330/kiwimu) · [官网](https://open330.github.io/kiwimu/) · 个人维护

**将教科书/PDF/网页转为 LLM 生成的互链学习维基**

基于 Bun 的 CLI 工具：通过 add 命令摄取 URL、PDF、DOCX、PPTX、Markdown 文档，LLM 生成保留章节结构的原始页与按概念拆分的概念页，并自动建立交叉链接与学习测验。支持 SM-2 间隔重复、知识图谱、KaTeX/Mermaid 渲染、拖选文本问答并一键升格为维基页。v1.2 加入基于嵌入的语义检索与全维基问答（RAG）、图片提取、增量摄取与费用预估。静态站点可部署到 GitHub Pages/Vercel，serve 模式提供管理与动态问答 API；运行时要求 Bun ≥ 1.3.14，不支持 Node.js/npx。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档摄取后自动生成原始页/概念页并互链，附测验与 SRS 复习
- Ask-the-Wiki：分块嵌入做语义检索，带引用回答全维提问
- 拖选文本弹窗提问，回答可一键升格为新概念页并去重
- 6 个 LLM 提供方接入，含本地 Ollama 与免费演示模式

## 适用场景

- 把整本教材转成可搜索、互链的个人学习维基
- 备考时生成测验并用间隔重复安排复习
- 在维基页上划选不懂的段落即时提问并沉淀为概念页
- 自托管部署静态学习站点分享给他人浏览

## 场景标签

`知识库管理` `知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: **Turn any textbook into your personal learning wiki**
> L64: - **LLM 기반 문서 분석** — 챕터/섹션 구조를 보존한 원본 페이지 + 핵심 개념별 자동 생성 페이지
> L77: - **6개 LLM 프로바이더** — Google Gemini, Azure OpenAI, OpenAI, Anthropic, Ollama(로컬·무료), OpenRouter

## 星数曲线

```mermaid
xychart-beta
    title "Open330/kiwimu 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-21 29 → 2026-12-20 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2b7d8acba4d6` · [字段定义](../../DATASET.md)*
