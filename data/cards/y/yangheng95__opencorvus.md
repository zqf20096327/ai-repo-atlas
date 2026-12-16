# yangheng95/opencorvus

⭐ 308 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yangheng95/opencorvus) · [官网](https://opencorvus.com) · 个人维护 · 中文 README

**多智能体编排运行时：执行数小时级工程与研究任务**

开源多智能体 harness，用户提交一份完整规格后由协调的专家小队（内置 122 个签名 squad）完成原始来源调研、实现、对抗性独立审计、自动自修复与验证交付。核心机制包括 DAG 编排与条件分支、带类型化溯源的宿主验证证据链、前缀稳定的无损上下文压缩（README 报告 94%+ KV 缓存命中率）、SQLite 事件账本跨重启恢复。提供 Tauri + SolidJS 桌面工作台与 CLI，运行时基于 Bun 1.4，需在线模型 provider；派生自 OpenCode 代码库，MIT 许可可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 122 个签名专家 squad，支持动态组合任务专属小队
- 独立对抗审计 squad 触发上游自动自修复
- SQLite 事件账本支持跨重启恢复长时任务
- 桌面/CLI/13 个聊天渠道三形态分发

## 适用场景

- 把一份完整工程规格交给小队自动实现并独立审计
- 需要数小时不间断运行且可断点恢复的 agent 任务
- 生成带溯源声明账本的研究报告与交付物

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source multi-agent harness for multi-hour work: hand OpenCorvus one full specification, and coordinated expert
> L72: - **Composable Expert Squads:** Choose from `122` signed squads or let Dynamic compose task-local specialists from 
> L82: 2. Connect any of the `87` supported model providers (local keys or self-hosted endpoints).

## 星数曲线

```mermaid
xychart-beta
    title "yangheng95/opencorvus 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 307 --> 309
    line [308, 308]
```

2026-12-14 308 → 2026-12-16 308（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `41d9b39e4419` · [字段定义](../../DATASET.md)*
