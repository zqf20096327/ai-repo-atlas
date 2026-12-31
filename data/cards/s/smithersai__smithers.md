# smithersai/smithers

⭐ 472 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**给开发者提供带构建缓存语义的持久化 TypeScript 编码代理工作流引擎**

基于 Effect 4 的 TypeScript 持久化工作流引擎，将编码代理任务声明为类型化 flow，先在内存中构建可打印的步骤图再执行；步骤通过 idempotencyKey、fileBoundary SHA-256 摘要、implementationVersion 等机制识别，输入未变化的已完成步骤在重跑或新增步骤时被复用。提供 smthrs CLI、@smthrs 平台与 flows 库、smithers-ci 增量 CI 工具，以及网页端 smithers.sh。需要 Node.js 22.19+ 与模型登录（Claude Code 或 Codex 账号）。面向希望在仓库中把 issue 转为可审查变更的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 步骤按读取内容哈希识别，输入未变的已完成步骤可复用
- 先构建纯声明式步骤计划图，再执行，避免直接花费 token
- 提供 smithers-ci：追踪文件输入复用未变更检查并按历史 PR 排序失败概率
- 支持在 Claude Code/Codex 等代理上通过 BYOA MCP 接入

## 适用场景

- 把仓库 issue 交给编码代理自动产出带测试的变更后人工审查
- 编辑代理流程后仅重跑受影响的步骤而保留已完成工作
- 为 TypeScript 仓库做增量 CI 并预测优先运行的检查

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L45: Run a coding agent in a repository you already have. You need Node.js 26.15.1 or later and a model login.
> L157: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-31"]
    y-axis "stars" 450 --> 474
    line [452, 454, 460, 468, 469, 470, 471, 472, 472]
```

2026-12-02 452 → 2026-12-31 472（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d000c7829af` · [字段定义](../../DATASET.md)*
