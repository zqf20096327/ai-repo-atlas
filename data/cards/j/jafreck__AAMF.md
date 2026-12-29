# jafreck/AAMF

⭐ 13 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jafreck/AAMF) · 个人维护

**用自主编码 Agent 跨语言迁移遗留代码库的编排框架**

TypeScript 编写的代码库跨语言迁移编排工具：以加权 DAG 调度规划任务，planner/worker/reviewer 三角色 Agent 执行翻译，每个任务与修复以 Git 提交（结构化 trailer）落盘，9 表 SQLite 记录计划、遥测与检查点；支持选择性 undo/rewind/retry/replan，用 SCIP 索引与 MCP 符号检索定位代码，21 个内置语言适配器在 OS 受限沙箱中运行目标工具链并直接校验退出码。需要 Node.js ≥26、Git ≥2.38、各语言 SCIP 索引器及 Agent runtime CLI，也可用 replay 模式离线确定性重放。面向需要大规模语言迁移存量代码的开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 DAG 编排：写锁与串行合并协调并发任务
- Git 原生状态管理：undo/rewind 基于原生提交回放，保留兄弟提交
- 21 个内置语言适配器，在 OS 受限沙箱内校验工具链退出码
- React Flow 实时仪表盘与 SQLite 账本提供运行可观测性

## 适用场景

- 把 TypeScript/Scala/Java 等遗留代码库批量迁移到目标语言
- 迁移中断后从检查点恢复、选择性撤销某个任务或单元
- 通过持久化 guidance 约束迁移策略并控制 token 预算

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: AAMF migrates codebases between programming languages with deterministic orchestration, Git-native state management,
> L9: - **3-role agents:** Only `planner`, `worker`, and `reviewer` roles exist, driven by one prompt builder (`buildPromp
> L29: - **Agent runtime CLI** (`copilot`, `claude`, `dsh`, or `agy`), or `"runtime": "replay"` for deterministic offline 

## 星数曲线

```mermaid
xychart-beta
    title "jafreck/AAMF 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-27 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0fe05f6755f7` · [字段定义](../../DATASET.md)*
