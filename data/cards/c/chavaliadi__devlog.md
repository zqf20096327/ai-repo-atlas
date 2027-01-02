# chavaliadi/devlog

⭐ 22 · TypeScript · 推送 2026-09-10 · [GitHub](https://github.com/chavaliadi/devlog) · 个人维护

**把开发者 commit 历史编译成日志、技能画像与简历条目的平台**

全栈开发者活动平台：通过 GitHub OAuth 与 Webhook 摄取提交流与代码 diff，用 Groq 上的 Llama 3 / GPT-OSS 模型生成日报、架构里程碑、技能画像和简历要点。架构上以 Express + BullMQ + Redis 做异步队列隔离耗时任务，Prisma + PostgreSQL 存储并按复合唯一键实现幂等摄入，支持本地时区分组的夜间定时汇总。提供零配置 Demo 工作区供无需 OAuth 即可评估。运行需自备 Node.js、PostgreSQL、Redis 与 Groq API key。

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

- commit diff 经 LLM 编译为日报、里程碑与简历要点
- BullMQ+Redis 异步队列隔离 AI 生成等耗时任务，带重试与 DB 级幂等
- 语义搜索不依赖向量库，由 Groq 后端动态编译相关性映射
- 内置 Demo 工作区：模拟 24 条提交即可端到端测试

## 适用场景

- 自动生成每日工程日志与架构演进时间线
- 从提交历史生成可粘贴的简历要点
- 面向招聘方展示语言分布与技能分类画像
- 无 GitHub OAuth 配置时快速体验完整流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L2: > **Developer Activity Intelligence Platform — compiling raw commit history and code diffs into structured engineeri
> L4: Devlog is an intelligent, full-stack platform designed to bridge the gap between low-level version history and profe
> L66: 2. **Latency Isolation via BullMQ & Redis**: When a webhook is received or a manual sync is clicked, the main Expre

## 星数曲线

```mermaid
xychart-beta
    title "chavaliadi/devlog 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 23
    line [13, 21, 22, 22]
```

2026-12-16 13 → 2027-01-02 22（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d157b8f7cb0f` · [字段定义](../../DATASET.md)*
