# ruvnet/agenticow

⭐ 59 · JavaScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/ruvnet/agenticow) · [官网](https://ruv.io) · 个人维护

**多智能体记忆的分支版本库：写时复制向量快照**

面向多智能体系统的嵌入式向量记忆存储，以写时复制方式实现分支：基于一个共享基础记忆可低成本创建用户/任务分支，查询读取父分支与本地编辑的合并结果，支持 diff/promote/rollback/checkpoint 等类 Git 操作，并提供 CLI 与 Node.js API。适用于 per-user 个性化、不可信数据隔离回滚、危险步骤前的检查点与合规溯源。以 npm 包发布，单 .rvf 文件运行，无需数据库服务器。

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

- 写时复制分支：~0.5 ms / 162 bytes 创建分支，与基础规模无关
- branch/checkpoint/rollback/diff/promote 等类 Git 记忆操作
- 单 .rvf 文件内嵌运行，无 DB 服务器与网络
- lineage() 溯源审计与按分支删除实现 GDPR 式擦除

## 适用场景

- 为每个用户/租户从共享基础记忆分支出独立个性化层
- 摄入不可信文档前先在沙箱分支验证，失败即回滚
- 智能体执行危险步骤前做检查点以便崩溃恢复
- 多租户 SaaS 中隔离并审计各租户的记忆变更

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Branch a base vector memory in ~0.5 ms / 162 bytes — independent of base size.** Exact read-through queries (paren
> L14: > **agenticow turns memory from a static database into a branchable runtime primitive for agents.**

## 星数曲线

```mermaid
xychart-beta
    title "ruvnet/agenticow 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-12-08"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 58]
```

2026-11-08 55 → 2026-12-08 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e8fe84658599` · [字段定义](../../DATASET.md)*
