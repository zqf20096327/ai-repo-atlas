# mimo-x/Code-Review-GPT-Gitlab

⭐ 816 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mimo-x/Code-Review-GPT-Gitlab) · [官网](https://mimo-x.github.io/Code-Review-GPT-Gitlab/) · 组织维护 · 中文 README

**面向 GitLab 研发团队的 LLM 辅助 Code Review 平台**

基于 Django（后端）与 Vue 3（前端）的 GitLab 代码审查工具，通过 Webhook 接收 MR 事件并发布行级审查评论。核心为自研 Review Agent：结合 AST 与符号依赖构建代码变更图（ChangeGraph），多 Agent 并行调查变更簇，经证据核验、语义去重与终审合并结论；提供日常/加强/专家三种审查力度与 Single-pass LLM、Claude Code 等可切换引擎。通过 Docker Compose 部署，含管理后台、模型配置与日志监控，审查摘要可推送至钉钉、飞书、企业微信。支持源码运行，依赖 Redis、Python 3.11/3.12 与 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研基于代码变更图的多 Agent 审查系统，评论定位到代码行
- 可插拔审查引擎：Review Agent、Single-pass LLM、Claude Code 可后台切换
- 统一模型服务层接入 OpenAI、Anthropic、Gemini、DeepSeek，支持私有化模型部署
- 多轮审查基于问题指纹追踪，复用历史讨论并原地更新审查总结

## 适用场景

- GitLab MR 创建或更新时自动触发代码审查
- 私有化部署 LLM 对内部代码做审查
- 将审查摘要同步推送到钉钉/飞书/企业微信

## 场景标签

`代码审查` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: > 一个利用 Agent 帮助我们在 GitLab 上进行 Code Review、提升研发效能的项目 💪🏻 自研基于代码变更图的多 Agent 审查系统，问题定位更准更全 🎁
> L62: 平台采用分层解耦的架构设计，以统一的审查流水线为核心，将代码托管平台、审查引擎、模型服务与结果发布相互解耦，支持不同审查方案的灵活接入与扩展。
> L83: 通过模型路由与供应商适配层统一接入 OpenAI、Anthropic、Gemini、DeepSeek 等模型服务，支持私有化模型部署与灵活切换。

## 星数曲线

```mermaid
xychart-beta
    title "mimo-x/Code-Review-GPT-Gitlab 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 814 --> 818
    line [817, 816, 815, 816, 816]
```

2026-12-04 817 → 2027-01-02 816（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `669351ad7b73` · [字段定义](../../DATASET.md)*
