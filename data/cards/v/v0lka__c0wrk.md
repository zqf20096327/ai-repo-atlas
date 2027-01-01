# v0lka/c0wrk

⭐ 48 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/v0lka/c0wrk) · 组织维护

**面向开发者的桌面 R&D AI 代理：规划-执行-审查一体化**

一款开源（MIT）桌面应用，将任务规划、并行子代理实现、diff 审查、修订、git 提交/推送整合为连续工作流，覆盖编码、研究与写作多步任务。核心机制包括：可审查的图状（DAG）计划、独立子代理并行执行、可恢复检查点、需用户预先批准的 goal 完成判据。分层安全策略按能力组设置 allow/user_confirm/deny。支持 Anthropic、OpenAI、Kimi 及兼容端点，嵌入向量通过捆绑的 ONNX Runtime 在本地计算。提供 macOS/Linux/Windows 预构建包（未签名）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可审查的 DAG 计划与并行隔离子代理，支持可恢复检查点
- goal 模式要求预先批准的 "done" 判据并自验证进度
- 本地 ONNX Runtime 嵌入，混合语义+词法搜索，尊重 .gitignore/.aiignore
- 分层安全：能力组策略、路径限制、命令黑名单与可选严格审查

## 适用场景

- 在桌面端完成从任务到提交的完整开发循环
- 让多步研究与编码任务按已批准计划自主推进
- 对接自有 OpenAI/Anthropic 兼容端点或本地模型

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L8: c0wrk is for work that won't fit in a single reply — research, coding, writing, anything that takes more than one st
> L14: - **One place for the whole build loop.** From a task to a shipped change without switching tools: review the plan,
> L19: - **Your model, your machine.** Works with Anthropic, OpenAI, ChatGPT, Kimi, and OpenAI- or Anthropic-compatible en

## 星数曲线

```mermaid
xychart-beta
    title "v0lka/c0wrk 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-25", "2027-01-01"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-12-02 44 → 2027-01-01 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3dc2f288b975` · [字段定义](../../DATASET.md)*
