# v0lka/c0wrk

⭐ 45 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/v0lka/c0wrk) · 组织维护

**面向研发写作与编码任务的桌面 AI Agent 应用**

桌面端 Agent 应用，将计划、实现、审查、修订与提交发布整合在一个流程中。任务被映射为图状计划，独立步骤以并行子代理执行，支持暂停恢复的检查点与步骤复用。用户在开工前审查计划，并预先批准可检查的完成定义（goal 模式）。工具按能力组管理并默认对变更操作要求确认，另含路径限制、命令黑名单等门控。支持多家模型端点与本地嵌入（ONNX Runtime），提供六个平台的预构建包，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 任务映射为可审查的 DAG 计划，独立步骤由并行子代理执行
- goal 模式：预先批准的完成定义，配合证据自验证直至目标达成或预算耗尽
- 分层安全：能力组 allow/user_confirm/deny 策略、路径限制、命令黑名单
- 混合语义+词法搜索，嵌入通过内置 ONNX Runtime 本地运行

## 适用场景

- 需要多步骤推进的研发与编码任务，在一个应用内完成计划到提交
- 审查 AI 代理的 diff 并按文件或代码块提交修改意见
- 在本地或受限网络环境下接入自选模型端点运行代理

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: c0wrk is for work that won't fit in a single reply — research, coding, writing, anything that takes more than one st
> L19: - **Your model, your machine.** Works with Anthropic, OpenAI, ChatGPT, Kimi, and OpenAI- or Anthropic-compatible en

## 星数曲线

```mermaid
xychart-beta
    title "v0lka/c0wrk 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 32 --> 46
    line [33, 34, 35, 36, 38, 39, 40, 43, 44, 43, 44, 45, 45]
```

2026-11-07 33 → 2026-12-07 45（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `38f8b95cab9b` · [字段定义](../../DATASET.md)*
