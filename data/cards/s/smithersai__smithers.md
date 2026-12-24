# smithersai/smithers

⭐ 472 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**给开发者的持久化 TypeScript 工作流引擎，缓存编码 agent 流程步骤**

基于 Effect 4 的 TypeScript 持久化工作流引擎，把编码 agent 流程定义为带类型的 flow，通过步骤的幂等键、文件边界 SHA-256 摘要与实现版本声明来复用输入未变化的已完成步骤，崩溃重启或修改流程时避免从头重跑。提供 Plan-before-run 的步骤图预览、smthrs CLI、smithers-ci 增量 CI 工具与浏览器端 Open Smithers 应用；面向使用 Node.js 22.19+ 的 TypeScript 开发者，需为 flow 的 model 字段配置凭据。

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

- 按输入字节哈希复用已完成步骤，修改流程不清零重跑
- 运行前打印步骤图（--plan），不建库不耗 token
- smithers-ci 追踪文件输入并按历史 PR 优先运行可能失败的检查
- 生态含 VibeLang DSL、GitHub Action 分发、PTY 多路复用器等仓库

## 适用场景

- 把 issue 转成带测试的代码变更供人工审核
- 编码 agent 流程修改后保留未受影响的步骤结果
- 为 TypeScript 仓库做增量式 CI 检查缓存

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L120: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 448 --> 474
    line [451, 450, 451, 452, 454, 460, 468, 469, 470, 471, 472, 472]
```

2026-11-25 451 → 2026-12-24 472（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7075ca1de19e` · [字段定义](../../DATASET.md)*
