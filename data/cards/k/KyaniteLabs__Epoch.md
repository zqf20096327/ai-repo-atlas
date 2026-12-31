# KyaniteLabs/Epoch

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/KyaniteLabs/Epoch) · [官网](https://kyanitelabs.tech/projects/epoch) · 组织维护

**给 AI agent 提供时间估算工具的 MCP 服务器**

基于 MCP 协议的时间估算工具服务器，面向工程负责人、规划者与 AI agent。以 26 个工具分六层提供：时区与日期运算、工作日计算（含 5 国节假日）、PERT/COCOMO II/Monte Carlo/关键路径/sprint 预测等估算方法、token 成本与模型对比、以及记录实际工时的反馈校准。内置参考数据库，开箱即用；支持 ai_native 双模式区分 AI 辅助与人工开发的基线。通过 npx 一条命令接入 Claude Code、Cursor、VS Code、Windsurf 等客户端，另提供 CLI、REST API 与 agent skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个 MCP 工具覆盖时间、日历、估算、成本、风险与反馈六层
- PERT、COCOMO II、Monte Carlo、参考类预测等既定估算方法的工具化封装
- 内置参考数据库开箱即用，记录实际工时后可自我校准
- ai_native 双模式基线（AI 辅助 vs 人工开发速度差异）

## 适用场景

- 让 AI 助手在回答工期问题时给出区间估算而非猜测
- 估算 50k-token 任务的成本并对比 16 个模型
- 用历史 velocity 数据做 sprint 预测与排期风险评分
- 记录估计值与实际值，持续追踪团队估算准确度

## 场景标签

 · 领域:开发工具/项目管理

## 证据(README 行号)

> L7: > Epoch is a time estimation MCP server that helps engineering leads, agents, and planners who need calibrated durat
> L48: MCP (Model Context Protocol) is how AI assistants like Claude connect to external tools. Think of it like a plugin 
> L55: claude mcp add epoch -- npx -y @kyanitelabs/epoch@0.8.0

## 星数曲线

```mermaid
xychart-beta
    title "KyaniteLabs/Epoch 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-31"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-31 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a8101f0c976e` · [字段定义](../../DATASET.md)*
