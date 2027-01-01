# smithersai/smithers

⭐ 472 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**为开发者运行编码 agent 的持久化 TypeScript 工作流引擎**

Smithers 将 coding-agent 的执行流程组织为基于 Effect 4 的类型化持久化流程：先构建可打印的步骤图再执行，通过 idempotencyKey、fileBoundary 与 implementationVersion 对步骤按输入字节哈希，使上游输出未变时下游步骤可复用而非从头重跑。提供 smthrs CLI、@smthrs/* 库、smithers-ci 增量 CI 以及网页端 Open Smithers。运行需 Node.js 22.19+，模型连接需账号登录或 API key。MIT 许可。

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

- 先规划后执行：Flow.make 在内存中构建步骤图，可打印查看
- 按输入字节哈希识别步骤，上游未变时复用已完成步骤
- smithers-ci 追踪文件输入复用未变更检查，按历史 PR 预测失败顺序
- Open Smithers 网页端支持附加 Claude Code/Codex/Cursor 等 agent（BYOA MCP）

## 适用场景

- 把 issue 自动转为带测试的代码改动供人审查
- 编辑 agent 流程后保留输入未变的已完成步骤
- 在 CI 中复用未变更检查并优先运行可能失败的测试
- 在网页端浏览仓库、审查 diff 并接入自己的 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L129: Smithers needs Node.js 22.19 or later. The release candidate is certified on Linux with Node 26.15.1. On Node 26, 
> L157: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2027-01-01"]
    y-axis "stars" 453 --> 473
    line [454, 460, 468, 469, 470, 471, 472, 472]
```

2026-12-03 454 → 2027-01-01 472（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e05d05fd901c` · [字段定义](../../DATASET.md)*
