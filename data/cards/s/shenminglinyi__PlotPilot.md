# shenminglinyi/PlotPilot

⭐ 1,498 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/shenminglinyi/PlotPilot) · 组织维护 · 中文 README

**面向长篇 AI 小说/剧本创作的剧情引擎内核**

定位为剧情引擎内核而非聊天式写作助手：通过叙事状态机（Story Bible、章级摘要链、故事线 DAG、伏笔注册表）、FAISS/ChromaDB 向量检索、十步章节生成管线、20+ 可覆写提示词接点和张力评分/文风漂移监控，在数十万字跨度里维护人物一致性与因果链。核心能力经 REST API 暴露，官方 Vue 工作台与 Tauri 桌面端只是其使用界面。写作需至少配置一个 LLM 凭证，断云时内核仍可完整运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 叙事状态机快照：Story Bible、摘要链、事件流、故事线 DAG、伏笔注册表
- FAISS/ChromaDB 本地向量检索与三元组索引，生成时召回历史内容注入上下文
- 20+ 提示词接点可经 YAML 提示包独立覆写，切换任务类型不改代码
- 张力评分、文风相似度偏离告警与定向修写的质量监控闭环

## 适用场景

- 无人值守推进长篇小说的章节规划、写作与状态维护
- 多故事线与伏笔管理，追踪因果链闭合
- 通过切换提示包产出不同体裁（短篇/长篇/游戏剧本）
- 基于内核 REST API 构建编辑器插件或上层应用

## 场景标签

`AI 写作` `知识图谱` `RAG` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L23: PlotPilot 是一个**剧情引擎内核（Narrative Engine Kernel）**，不是聊天式写作助手，也不是一组提示词模板。
> L29: 这不是提示词优化问题，而是**系统工程问题**。PlotPilot 的答案是：构建一套完整的剧情状态管理基础设施，让 LLM 只做它最擅长的事——在结构化上下文中生成高质量叙事片段。
> L134: |AI 接入|OpenAI 兼容协议 / Anthropic Claude / 火山方舟 Doubao|统一接口抽象，模型切换不改业务代码|

## 星数曲线

```mermaid
xychart-beta
    title "shenminglinyi/PlotPilot 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 1497 --> 1499
    line [1498, 1498]
```

2026-12-28 1,498 → 2026-12-29 1,498（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `988f771409d4` · [字段定义](../../DATASET.md)*
