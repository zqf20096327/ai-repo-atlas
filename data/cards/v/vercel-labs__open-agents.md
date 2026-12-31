# vercel-labs/open-agents

⭐ 5,952 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/vercel-labs/open-agents) · [官网](https://open-agents.dev) · 组织维护

**云端后台编码 agent 模板，已迁移至 eve 框架**

Vercel 开源的云端后台编码 agent 模板，展示如何在 Vercel 云端运行编码 agent：在 Slack/GitHub 中触发、在隔离沙箱中执行代码、自动提交并开启 PR。该项目已迁移至 eve 框架，README 将原有能力对应到 eve 的三套模板（编码 agent、Slack 知识助手、issue 转 PR 工厂），新用户被引导用 npx 命令初始化 eve 项目；本仓库仅保留 open-agents.dev 站点源码，旧版本可查阅指定 commit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Slack/GitHub 触发、沙箱执行、自动开 PR 的云端编码 agent 能力对应表
- 会话在 Vercel Workflows 上持久化，模型经 AI Gateway 路由
- npx eve init 一条命令初始化新 agent 项目
- 仓库保留原站点源码与旧版 commit 引用

## 适用场景

- 在云端运行后台编码 agent 处理 bug 与代码审查
- 从 GitHub issue 自动生成待审查的草稿 PR
- 为团队搭建带引用出处的 Slack 知识助手

## 场景标签

`编码 Agent` `代码审查` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L3: Open Agents showed how to run background coding agents in the cloud on Vercel. That work continues in **eve**, Verce
> L29: |Multi-model access|Models route through AI Gateway|

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/open-agents 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5917 --> 5955
    line [5920, 5923, 5925, 5927, 5928, 5929, 5931, 5934, 5933, 5934, 5935, 5937, 5936, 5940, 5939, 5942, 5945, 5946, 5947, 5946, 5948, 5949, 5950, 5951, 5952, 5952]
```

2026-12-02 5,920 → 2026-12-31 5,952（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8dcece0a5bb9` · [字段定义](../../DATASET.md)*
