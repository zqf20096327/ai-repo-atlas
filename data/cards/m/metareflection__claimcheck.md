# metareflection/claimcheck

⭐ 37 · JavaScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/metareflection/claimcheck) · 个人维护

**为 Dafny 引理与自然语言需求的语义一致性提供 LLM 审计的 CLI**

面向形式化验证工作流的审计工具：当有人（人或 agent）声称"需求 X 由引理 Y 覆盖"时，claimcheck 通过往返流程核验——先把引理转回英文（转写阶段看不到需求原文），再用另一个模型对比回译与需求，输出 confirmed/disputed 判定。提供两阶段（结构性分离）、单提示、Claude Code 管道三种模式；附带 5 个测试项目、36 对基准（含 8 个故意错误引理），报告两阶段模式准确率 96.3%。以 npm 全局包、CLI、stdin JSON 与 JS 库形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转写阶段隔离需求原文以防锚定偏差，支持两阶段/单提示/Claude Code 三种模式
- 支持 Anthropic API、Vertex AI、AWS Bedrock 三种后端路由
- 输出分级判定：confirmed/disputed/JUSTIFIED/PARTIALLY_JUSTIFIED/NOT_JUSTIFIED/VACUOUS
- 附带 36 对需求-引理基准与三模式对比数据

## 适用场景

- 核验 AI 生成的 Dafny 引理是否真实覆盖需求语义
- 形式化验证项目中批量审计需求-引理映射
- 在 CI 中以 JSON 管道形式接入引理审计

## 场景标签

 · 领域:软件工程/形式化验证工具

## 证据(README 行号)

> L3: Does a Dafny lemma actually mean what a natural language requirement says? Dafny can verify proofs, but it can't ver
> L5: Someone else (Claude Code, a human, any agent) writes the lemmas and claims "requirement X is covered by lemma Y." C
> L163: By default, claimcheck calls the Anthropic API directly using `ANTHROPIC_API_KEY`. You can route through other bac

## 星数曲线

```mermaid
xychart-beta
    title "metareflection/claimcheck 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-27", "2026-12-07"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-07 33 → 2026-12-07 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b3a4ddc417fa` · [字段定义](../../DATASET.md)*
