# nexus9888/hermes-memory-skills

⭐ 50 · Python · 推送 2026-11-19 · [GitHub](https://github.com/nexus9888/hermes-memory-skills) · 个人维护

**为 Hermes Agent 提供跨后端的记忆整理技能（三阶段 consolidation）**

一组面向 Hermes Agent 的记忆卫生技能，可在内置 MEMORY.md 与 Holographic（SQLite + HRR 向量、信任评分）两种记忆后端之间自动检测并路由：运行时读取 config.yaml 的 memory.provider，Phase 2 分发到 memory() 或 fact_store()/fact_feedback()。核心是三阶段后台记忆整理（Light/Deep/REM），内置 Phase 2.5 Condensation 以取代被弃用的 memory-lean-check 技能。通过 git clone 或 hermes skills 命令安装，建议以 cron 每 6 小时运行。不支持的提供商会报告 BLOCKED，不做回退写入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时检测记忆后端（内置 / Holographic / 不支持）并自动路由工具
- 三阶段整理流程：候选审核、评分晋升、模式提取
- 内置 Phase 2.5 Condensation 处理内置后端膨胀与 Holographic 陈旧事实衰减
- 提供 cron 定时任务配置示例

## 适用场景

- 给使用不同记忆后端的 Hermes Agent 安排周期性记忆整理
- 在 Holographic 后端下按信任评分淘汰无用事实
- 合并管理记忆晋升与容量清理，减少独立 cron 任务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: These are the memory-agnostic versions of the original hermes-memory-skills. They auto-detect which memory provider 
> L11: Rather than making users choose between backends OR skills, these skills detect the active backend at runtime and a
> L34: - Phase 0 backend detection from `config.yaml`

## 星数曲线

```mermaid
xychart-beta
    title "nexus9888/hermes-memory-skills 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-21", "2026-12-01"]
    y-axis "stars" 46 --> 51
    line [48, 49, 48, 47, 48, 49, 50, 50]
```

2026-10-29 48 → 2026-12-01 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7d146534f308` · [字段定义](../../DATASET.md)*
