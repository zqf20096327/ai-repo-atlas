# smithersai/smithers

⭐ 471 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**给开发者的持久化编码 Agent 工作流引擎，带类构建系统缓存**

基于 TypeScript 与 Effect 的持久化工作流引擎，把编码 Agent 的编排定义为带类型的 flow：先声明纯 schema 生成可打印的步骤图再执行，步骤按所读内容（幂等键、文件边界 SHA-256 摘要、实现版本）识别，使修改 flow 或上游重跑后仍保留输入未变的已完成步骤。附 smithers-ci 增量 CI 工具、smithers.sh 网页应用与 @smthrs SDK，需 Node.js 22.19+，库从 npm 安装，发布候选版本认证于 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 步骤按读取内容的哈希识别，flow 修改后复用未变步骤
- 执行前在内存中构建可打印的步骤计划图
- smithers-ci 追踪文件输入复用未变检查并预测失败顺序
- 网页端可挂接 Claude Code/Codex/Cursor 等 agent（BYOA MCP）

## 适用场景

- 让编码 Agent 自动把 issue 转为待审查的代码改动
- 为 TypeScript 仓库做增量 CI，跳过未变文件的检查
- 编排需要人工审批、重试与崩溃恢复的多步骤 Agent 流程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 448 --> 473
    line [450, 451, 450, 451, 452, 454, 460, 468, 469, 470, 471, 471]
```

2026-11-22 450 → 2026-12-21 471（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b9558a8902a7` · [字段定义](../../DATASET.md)*
