# smithersai/smithers

⭐ 469 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**面向开发者的持久化 TypeScript 编码 agent 工作流引擎**

基于 Effect 4 的持久化工作流引擎：以类型化 flow 定义编码 agent 流程，先在内存中构建可打印的步骤图再执行；步骤通过 idempotencyKey、fileBoundary 哈希与 implementationVersion 标识，上游输出字节未变时复用已完成步骤而非重跑。提供 smthrs CLI、@smthrs/* SDK、smithers-ci 增量 CI 工具（bubblewrap 隔离回放校验），支持 Node.js 22.19+，库从 npm 安装，许可为 MIT。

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

- 步骤按读取内容的哈希标识，输入不变时复用已完成步骤
- Flow.make 先构建步骤图并打印，再执行
- smithers-ci 读取现有 GitHub Actions YAML 并回放校验缓存正确性
- 支持通过 BYOA MCP 附加 Claude Code、Codex、Cursor 等 agent

## 适用场景

- 把 issue 转为带测试的代码变更供人工审查
- 为编码 agent 流程提供崩溃后可续跑的持久化执行
- 为含 agent 步骤的仓库做增量 CI 缓存回放校验

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L127: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-16"]
    y-axis "stars" 447 --> 471
    line [449, 450, 451, 450, 451, 452, 454, 460, 468, 469, 469]
```

2026-11-17 449 → 2026-12-16 469（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4312d2da01f6` · [字段定义](../../DATASET.md)*
