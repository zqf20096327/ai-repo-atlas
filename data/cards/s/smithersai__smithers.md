# smithersai/smithers

⭐ 468 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**给编码 agent 编排持久化工作流的 TypeScript 引擎**

基于 Effect 4 的持久化 TypeScript 工作流引擎，用于编排编码 agent：先以纯 schema 声明生成可打印的步骤图再执行；步骤以读取内容（SHA-256 文件摘要、幂等键、实现版本声明）识别，输入不变时跨运行复用已完成步骤，修改流程或上游重跑可保留缓存。附带 smithers-ci 读取既有 GitHub Actions YAML 做增量回放缓存，并在隔离沙箱中校验缓存与基线一致性。需要 Node.js 22.19+，经认证的平台为 Linux。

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

- 步骤按输入字节哈希识别，改流程可复用已完成步骤
- 执行前在内存构建可打印的步骤计划图
- smithers-ci 读取现有 GitHub Actions YAML 并在隔离副本回放校验缓存一致性
- 提供 smthrs CLI、@smthrs/* Effect SDK 与 Smithers Cloud

## 适用场景

- 把 issue 交给编码 agent 流程产出可审查的代码变更
- 为 agent 流程构建带步骤级缓存的快速 CI
- 在崩溃恢复或流程调整后避免从头重跑 agent 步骤

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Smithers maintains your codebase. It turns issues into tested changes for you to review. Flows beside your code def
> L23: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L127: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 438 --> 470
    line [440, 446, 448, 449, 450, 451, 450, 451, 452, 454, 460, 468]
```

2026-11-07 440 → 2026-12-07 468（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `fca7c8b08430` · [字段定义](../../DATASET.md)*
