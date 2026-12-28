# oldskultxo/aictx

⭐ 58 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/oldskultxo/aictx) · [官网](https://aictx.org) · 个人维护

**为 AI 编码代理提供仓库级任务连续性运行时，避免每次会话冷启动**

AICTX 是一个仓库本地的连续性运行时：编码代理可通过显式任务 ID 创建、检查点、恢复任务，切换代理时继承可检查的工作状态。保留内容覆盖任务状态（每任务 20 个修订版本、冲突写入报错）、证据分离（报告成功与进程退出分开记录）、漂移抑制（commit/分支/路径变化时压制过期指引）。检查点存储于本地 .aictx/ 目录，需代理主动保存，无云端同步、模型调用与任务调度器；README 声明成本收益需自行测量。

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

- 显式任务 ID 的创建、检查点与跨代理恢复流程
- 证据机制：报告的成功与进程退出分离记录
- 漂移检测：commit/分支/文件变化时压制过期指引
- 通过本地 MCP 提供 aictx_transfer 工具

## 适用场景

- 切换不同编码代理时继承未完成的任务状态
- 多代理并行开发时避免互相覆盖任务写入
- 代理崩溃后从最近检查点恢复工作

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Switch coding agents without losing your place.**
> L11: A parser fix is blocked. A different agent starts working on billing. Which task should it inherit? AICTX lets the 
> L34: The first command returns the parser checkpoint. The second creates an independent task. Run `aictx transfer list` 

## 星数曲线

```mermaid
xychart-beta
    title "oldskultxo/aictx 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 57 --> 60
    line [59, 58, 58]
```

2026-11-29 59 → 2026-12-28 58（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9b8066e61cc8` · [字段定义](../../DATASET.md)*
