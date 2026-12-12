# microsoft/waza

⭐ 1,536 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/waza) · [官网](https://microsoft.github.io/waza/) · 组织维护

**微软出品的 AI agent 评测 CLI：可复现场景、评分与证据**

Go 编写的命令行工具，用于评测技能、prompt、agent 工作流与自定义 agent：编写仓库、CLI 与 MCP 场景，运行带评分的试验（graders），并查看证据。支持 CI 回归门禁、离线 harness、Harbor 导入导出、checkpoint 与持久执行、OpenTelemetry 遥测导出。提供二进制安装脚本、源码构建与 azd 扩展三种获取方式；内置 Copilot CLI 执行器，首次使用时解压到本地缓存。含可选 Lab 面板与默认开启的产品遥测（可用参数关闭）。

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

- 场景化评分试验与证据（evidence）检查
- CI 回归门禁与生成式 CI 集成
- Harbor 导入导出与 --engine harbor 互操作
- checkpoint 创建/恢复与执行血统（lineage）记录

## 适用场景

- 为 agent 工作流建立可复现的评测场景与评分标准
- 在 CI 中做 agent 回归测试门禁
- 记录并审计 agent 运行的执行证据与遥测
- 以 azd 扩展形式在 Azure 开发流程中运行评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Go CLI for evaluating skills, prompts, agent workflows, and custom agents — author repository, CLI, and MCP scenar
> L16: → CI regression gates.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/waza 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1507 --> 1538
    line [1509, 1511, 1513, 1515, 1516, 1517, 1518, 1520, 1521, 1522, 1525, 1529, 1530, 1531, 1534, 1533, 1534, 1536]
```

2026-11-13 1,509 → 2026-12-12 1,536（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4d2e2a1cbef2` · [字段定义](../../DATASET.md)*
