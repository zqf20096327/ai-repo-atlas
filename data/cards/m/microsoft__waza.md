# microsoft/waza

⭐ 1,530 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**面向开发者的 AI agent 工作流评测 CLI（评分、证据、CI）**

微软出品的 Go 命令行工具，用于评估技能、提示词、agent 工作流与自定义 agent：编写仓库/CLI/MCP 场景，运行带评分器的可重复试验并检查证据，支持 CI 回归门禁。提供二进制脚本、源码构建与 azd 扩展三种安装途径，含 `waza update` 自更新、检查点与执行溯源、OpenTelemetry 遥测导出。产品使用遥测默认开启，可用环境变量或配置关闭；原生沙箱 provider 未包含，公开聊天面板需另行配置。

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

- 可重复评测场景 + 评分器 + 证据链，支持 CI 回归门禁
- checkpoint 创建/恢复与执行尝试血缘记录
- 执行遥测可导出为 OTLP/JSON 或发送到 OTLP/HTTP 收集器
- 三种安装途径：二进制脚本、源码构建、azd 扩展

## 适用场景

- 在 CI 中为 agent 工作流建立回归评测门禁
- 用固定场景与评分器反复测试 agent 或技能改动
- 审查评估运行的证据与执行遥测数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L17: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 18 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1417 --> 1540
    line [1494, 1496, 1427, 1506, 1508, 1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530]
```

2026-10-31 1,494 → 2026-12-04 1,530（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b2560f8c200a` · [字段定义](../../DATASET.md)*
