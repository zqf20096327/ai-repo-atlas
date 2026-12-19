# smithersai/smithers

⭐ 470 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**给开发者的持久化 TypeScript 编码 agent 工作流引擎**

基于 Effect 4 的持久化工作流引擎，把编码 agent 流程定义为类型化 flow：先以纯 schema 声明步骤并生成可打印的步骤图，再按读取内容（idempotencyKey、fileBoundary 哈希、implementationVersion）标识步骤，上游输出字节不变时复用已完成步骤而非从头重跑。以 npm 库、smthrs CLI 与 smithers-ci 增量 CI 工具形式分发，另提供 smithers.sh 网页端浏览仓库并接入自有 agent（BYOA MCP）。发布候选版认证于 Linux，需 Node.js 22.19+。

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

- 步骤按输入字节哈希缓存，编辑 flow 保留未变更步骤的结果
- Flow.make 在内存中先构建步骤图，可打印后再执行
- smithers-ci 追踪文件输入复用未变更检查并预测失败顺序
- smithers.sh 支持 fork 与通过 BYOA MCP 挂接 Claude Code/Codex 等代理

## 适用场景

- 把 issue 转成带测试的代码变更供人工审查
- 修改编码 agent 流程而不重跑未变化的步骤
- 为 TypeScript 项目运行增量 CI 并回放比较耗时

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L118: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19"]
    y-axis "stars" 448 --> 472
    line [450, 451, 450, 451, 452, 454, 460, 468, 469, 470]
```

2026-11-20 450 → 2026-12-19 470（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `935d0c7c89c0` · [字段定义](../../DATASET.md)*
