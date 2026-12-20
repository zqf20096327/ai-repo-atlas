# lerugray/generalstaff

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/lerugray/generalstaff) · 个人维护

**本地优先的 AI 编码 Agent 调度器：以验证门把关自动写码结果**

GeneralStaff 是一个本地运行、自带密钥（BYOK）的自主编码 Agent 调度器：用户用自然语言描述任务，Agent 执行后须通过验证门才能合入——运行用户指定的 verification_command 测试、检查 diff 非空、并由第二个审查 AI 确认改动符合任务范围，任一失败即回滚。所有提示、响应、工具调用与 diff 写入本地 PROGRESS.jsonl 审计日志。还支持验证其他来源（如 Claude Code、Cursor）的改动，以及自主模式、桌面 Workbench、本地仪表盘等可选层。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 验证门为代码而非提示：测试通过+diff 非空+独立 AI 审查三重检查，失败即回滚
- 完整审计日志（PROGRESS.jsonl）记录每轮提示、响应、工具调用与 diff
- changeset bundle/verify 可验证来自 Claude Code、Cursor 等其他 Agent 的改动
- 本地优先、BYOK、无遥测，可选 spec-anchor 门与自主模式

## 适用场景

- 让 AI Agent 自动完成编码任务时防止未经验证的改动进入主分支
- 对自己或其他 Agent 产出的改动做隔离回放验证并出收据
- 在本地通过对话调度多个 AI Agent 分工完成项目工作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: GeneralStaff: a verification gate for autonomous coding agents. Your agent says the work is done; it doesn't get the
> L20: The gate is code, not a prompt. Every cycle runs `verification_command` (your tests), checks the diff is non-empty,

## 星数曲线

```mermaid
xychart-beta
    title "lerugray/generalstaff 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e57edc451f5d` · [字段定义](../../DATASET.md)*
