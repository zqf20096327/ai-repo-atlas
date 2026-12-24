# 100yenadmin/hermes-plan-mode

⭐ 1,281 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/100yenadmin/hermes-plan-mode) · 个人维护

**Hermes Agent 的强制计划模式插件：只读探索，批准前锁定编辑工具**

为 Hermes Agent 提供计划模式的插件：进入计划阶段后仅放行只读工具，文件写入、补丁、终端、代码执行、子代理与 MCP 工具在 pre_tool_call 钩子处被阻止，直到用户批准计划。计划以 Markdown 写入 .hermes/plans，通过审批卡（自动接受编辑/逐文件审查/继续计划）确认，批准后同一回合内按 todo 列表执行，并可在 Telegram/Discord/Slack 等平台显示实时进度卡。需要 Hermes ≥0.21.3，通过 hermes plugins install 安装，无 API key 与额外依赖。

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

- pre_tool_call 钩子处强制锁定非只读工具，计划未批准前编辑被阻止
- 审批卡支持自动接受、逐文件审查与继续计划三种选择，计划变更需重新批准
- 同一回合内执行计划并以 todo 列表跟踪进度，多平台实时进度卡
- 默认阻止 git commit/push，除非用户要求提交

## 适用场景

- 让 Hermes Agent 先出计划再动手，避免未经确认的文件改动
- 在 Telegram/Slack 等消息平台上审批和跟踪代理的代码修改计划
- 逐文件审查每次 write_file/patch 后再应用

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Plan mode for Hermes Agent: it explores read-only and writes a plan, and its edit tools stay blocked until you appro
> L45: - **A real lock.** While it plans, Plan Mode lets through only a short read-only list of tools and blocks the rest
> L66: Compared with other plan modes · Security model ·

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-plan-mode 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1414
    line [47, 48, 346, 344, 569, 652, 694, 742, 767, 773, 779, 786, 792, 1247, 1290, 1286, 1285, 1286, 1285, 1286, 1283, 1281]
```

2026-11-25 47 → 2026-12-24 1,281（+1,234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1dc8ecb767f3` · [字段定义](../../DATASET.md)*
