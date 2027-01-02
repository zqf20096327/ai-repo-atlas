# chavaliadi/conquer

⭐ 23 · TypeScript · 推送 2026-12-16 · [GitHub](https://github.com/chavaliadi/conquer) · [官网](https://conquer-drab.vercel.app) · 个人维护

**面向求职者的简历感知自适应技术面试模拟平台**

Next.js 15.5 全栈应用，模拟技术、行为与架构面试：解析用户简历 PDF，分块嵌入后按对话轮次做余弦相似度检索；按面试轨道构建概念 DAG，依据得分在概念树中前进或回退，并以最近 2 轮滑动平均动态调整难度；每轮将 LLM 评分（80% 权重）与响应长度、STAR 结构、代码块等确定性指标混合计分，并维护会话级候选人画像与跨会话进度统计。LLM 路由按 Groq→Gemini→OpenAI 顺序回退。需要 Groq API key 及 Neon PostgreSQL、Clerk 账户方可运行。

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

- 简历 RAG：约 600 字符重叠分块嵌入，注入 top-2 相关片段
- 概念图遍历与动态难度控制器（Easy→Medium→Hard）
- 混合评分：LLM 权重 80% + 长度/STAR/代码块确定性检查
- 多提供商回退网关：Groq→Gemini→OpenAI，原生 fetch 适配

## 适用场景

- 准备工程面试时针对自己简历中的项目被追问
- 按 DSA/系统设计/行为面等轨道练习并跟踪弱项
- 获得逐题评分与 STAR 结构反馈报告

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: > Conquer is an advanced, AI-driven adaptive technical interview preparation platform designed to simulate real-worl
> L29: Conquer is built to bridge the gap between solving coding exercises (e.g., LeetCode) and passing actual engineering
> L83: * **Inference Provider**: Groq Cloud for low-latency AI inference, with fallbacks to Google Gemini.

## 星数曲线

```mermaid
xychart-beta
    title "chavaliadi/conquer 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 24
    line [13, 21, 22, 23, 23]
```

2026-12-16 13 → 2027-01-02 23（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `799d61b2fae5` · [字段定义](../../DATASET.md)*
