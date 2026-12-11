# microsoft/waza

⭐ 1,534 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**评测 AI agent 工作流、自定义 agent 与技能的 CLI 工具**

微软出品的 Go 语言 CLI，用于对 skills、prompts、agent 工作流和自定义 agent 编写可重复场景并运行带评分的试验（graded trials），检查证据（evidence），支持 CI 回归门禁。提供离线 harness、认证工作流评测、MCP 场景、checkpoint 恢复与 OpenTelemetry 遥测导出。安装方式包括二进制安装脚本、源码构建与 azd 扩展；产品遥测默认在开发者机器上启用（CI 中不收集），可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可重复场景 + 评分器（graders）+ 证据检查的 agent 评测 harness
- 支持 MCP 场景与 CI 回归门禁集成
- checkpoint 创建/恢复与执行谱系（lineage）记录
- 可通过 azd 扩展形式使用，支持 OpenTelemetry 遥测导出

## 适用场景

- 为 agent 工作流建立可重复的评测场景与回归测试
- 在 CI 中设置 agent 质量回归门禁
- 检查 agent 运行的证据与遥测数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1506 --> 1536
    line [1508, 1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1534]
```

2026-11-12 1,508 → 2026-12-11 1,534（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dfc809d52b04` · [字段定义](../../DATASET.md)*
