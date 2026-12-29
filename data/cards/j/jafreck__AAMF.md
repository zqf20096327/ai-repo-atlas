# jafreck/AAMF

⭐ 13 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jafreck/AAMF) · 个人维护

**协调多个编码 agent 完成大规模语言迁移的编排框架**

AAMF（Autonomous Agent Migration Framework）是一个面向大规模代码语言迁移（如 C 到 Rust、Python 到 TypeScript）的 agent 编排框架，供需要迁移超出单个 agent 处理能力的代码库的团队使用。其机制包括：用 Lore（SCIP）对源码做结构化索引、在规划阶段构建 Unit 与 Task DAG、以独占文件写锁持续调度任务、对每个任务做语义审计，单元级运行 build/lint/test 并修复失败，全部检查点与发现记录在 14 表 SQLite 账本中，支持暂停、恢复、回退与重试。迁移结果不自动落到用户分支，需显式 export 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SCIP 结构化索引与 Unit/Task DAG 的迁移规划与调度
- 任务仅写代码，单元级 build/lint/test 验证与并行修复 agent 分区
- 14 表 SQLite 账本记录检查点、门禁运行与越界编辑，支持 resume/rewind/retry
- 已迁移 SQLite、zstd、lz4 三个 C 项目到 Rust，并附测试数与输出一致性数据

## 适用场景

- 把超出单个 agent 处理能力的大型 C 代码库迁移到 Rust
- 在迁移过程中保留人工审查与接受控制
- 迁移中断后从检查点恢复或回退到指定阶段

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: AAMF is an agent orchestration framework for large-scale language migrations, such as C to Rust or Python to TypeSc
> L64: - One supported provider runtime: **Copilot CLI** (`copilot`, the default), **Claude Code CLI** (`claude-code`), **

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `982fd0e1ea16` · [字段定义](../../DATASET.md)*
