# 100yenadmin/hermes-personal-assistant

⭐ 403 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**为 Hermes agent 提供待办代办执行与审批门控的插件**

Personal Assistant 是 Hermes agent 的持久化个人事务插件：在真实网站上代为检索并填写表单，停在最终提交按钮前，输出包含地点、时间、价格、取消条款与证据的审批包，等待用户明确确认。提供持久上下文恢复、跨重启的动作状态、可重放安全动作、精确动作授权钩子与可选的 Daily Ops、电话（模拟）、会话证据投递等功能。以 hermes plugins 命令安装，数据存于 profile 内 SQLite 账本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 真实站点填表并在最终按钮前停止，输出审批包等待用户确认
- pre_tool_call / pre_llm_call 钩子实现精确动作授权与上下文注入
- SQLite 账本持久化行程、凭证回执与对账状态，跨重启可恢复
- 电话功能为 loopback 模拟器，不拨打真实号码

## 适用场景

- 让 agent 代为预订餐厅/行程并在提交前人工确认
- 日历、收件箱、家庭事务与购物的持久化代办工作流
- 跨会话保存偏好、人员与 SOP 供 agent 读取

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Personal Assistant for Hermes
> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps
> L36: The plugin combines durable context, replay-safe actions, workflow

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-personal-assistant 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 448
    line [8, 10, 160, 159, 160, 224, 406, 408, 407, 406, 407, 405, 404, 403]
```

2026-11-27 8 → 2026-12-26 403（+395）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `40db7088518d` · [字段定义](../../DATASET.md)*
