# PriyanshuBh/DeepPr

⭐ 110 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/PriyanshuBh/DeepPr) · [官网](https://deeppr.d1i2c97iv74gio.amplifyapp.com/) · 个人维护

**接入 GitHub 仓库的自动化 AI 代码审查应用，自动评审 Pull Request**

以 GitHub App 形式集成的自动化代码审查服务：开发者打开 PR 后，后端通过 webhook 触发异步审查流程，用 RS256 JWT 获取安装令牌拉取 diff，经 LangChain 流水线调用 Google Gemini 生成结构化审查结果，在 PR 上发布摘要评论与行内注释。针对大 diff 采用 Pinecone 向量检索分段，通过 mem0 在 Pinecone 中保存仓库级记忆以延续团队约定。部署为 Next.js 前端（AWS Amplify）与 FastAPI 后端（Render），使用需自备 Pinecone 索引、Gemini API key 与 GitHub App。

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

- GitHub App 一键安装，PR 自动触发异步审查
- mem0 + Pinecone 跨 PR 持久化仓库记忆与团队约定
- 大 diff 经 LangChain 分块后用 Pinecone 向量 RAG 检索关键片段
- 输出 PR 摘要评论与逐行内联注释

## 适用场景

- 给团队仓库装上自动 PR 审查，无需成员配置 API key
- 大体积 PR 超出模型上下文时的分段语义审查
- 让审查器记住并持续执行团队代码风格规则

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L42: **DeepPR** is an automated, context-aware AI GitHub Code Reviewer that integrates into any repository via a native 
> L94: 5. **Review Generation:** The LangChain pipeline prompts Google Gemini with the code diff and repo memory, outputti
> L51: - **Frictionless One-Click Install:** No user API keys or personal access tokens needed. Teams install the **DeepPR

## 星数曲线

```mermaid
xychart-beta
    title "PriyanshuBh/DeepPr 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 41 --> 120
    line [47, 58, 63, 69, 71, 73, 76, 80, 81, 83, 82, 86, 90, 95, 99, 100, 102, 103, 114, 111, 113, 111, 111]
```

2026-11-18 47 → 2026-12-17 111（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e8bbd43831bc` · [字段定义](../../DATASET.md)*
