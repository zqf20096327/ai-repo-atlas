# jafreck/RewriteAlmostAnything

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jafreck/RewriteAlmostAnything) · 个人维护

**用 agent 集群结构化迁移遗留代码库到目标语言**

RAA 通过结构分解源代码库并以确定性编排的 agent 集群完成跨语言代码迁移：预先映射依赖、按关键路径并行执行三角色（plan/build/review）工作流，agent 按需查询源码的 SCIP 结构索引获取符号与关系。每个模块在隔离沙箱中用真实工具链构建、测试并可选对照 oracle，失败进入有界修复循环。所有步骤以 Git 提交保存，支持暂停恢复、选择性撤销与导出，本地仪表盘实时展示进度与成本。需要 Node.js ≥26、Git ≥2.38、各语言 SCIP 索引器与 agent 运行时 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三角色（plan/build/review）agent 工作流与关键路径并行调度
- Git 原生检查点：可暂停、恢复、选择性撤销单个任务或模块
- 基于 SCIP 索引的代码感知 agent，按需查询符号与关系
- 支持 21 种内置语言适配器，沙箱内真实工具链验证与修复循环

## 适用场景

- 把 TypeScript 等语言的遗留代码库迁移到 Rust 等目标语言
- 分模块并行推进大规模代码现代化改造并逐步审查合并
- 在迁移过程中随时追加指导、调整检查或切换模型后恢复运行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Rewrite Almost Anything migrates codebases between programming languages by structurally decomposing the reference 
> L18: - **Coordinated parallel execution:** RAA maps dependencies up front, runs independent modules in parallel prioriti
> L21: - **Focused, codebase-aware agents:** A simple three-role workflow (plan, build, review) keeps migrations predictab

## 星数曲线

```mermaid
xychart-beta
    title "jafreck/RewriteAlmostAnything 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-30 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cfc218ab3080` · [字段定义](../../DATASET.md)*
