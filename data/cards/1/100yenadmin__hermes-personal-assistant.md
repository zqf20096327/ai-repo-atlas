# 100yenadmin/hermes-personal-assistant

⭐ 407 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**Hermes agent 的个人事务插件：真实网站代办到最终确认前停下**

面向 Hermes agent 的持久化个人事务插件，覆盖日历、会议、收件箱、家庭事务、购物与旅行等领域工作流。核心机制包括跨会话的持久上下文与账本（SQLite）、可回放安全动作、精确动作授权（绑定单个工具调用与完整参数）、审批门（填完所有字段后停在最后按钮，等待用户确认）与可选证据交付。当前已知限制：尚未在真实账户上完成过一次实盘预订，电话为模拟回环。以 hermes plugins install 方式安装，Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 审批门机制：填完所有字段后停在最后按钮，展示含价格与取消条款的审批包
- 精确动作授权：将一次工具调用绑定到完整参数与可信运行时身份
- SQLite 持久账本记录行程、回执、对账状态，跨重启保留
- pa_call 基于回环模拟器准备通话卡片，不拨打真实号码

## 适用场景

- 让 agent 在真实网站上完成餐厅或行程的预订准备，人工最后确认
- 跨会话跟进承诺与待办的日常事务管理
- 用只读日报视图汇总已接受来源的优先级与账户动态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L27: 3. **See the prepared result.** PA searches the real site, fills every field, and stops at the final button. It sho
> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps
> L56: - **Exact-action authorization:** an explicitly scoped PA workflow can bind one

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-personal-assistant 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 448
    line [8, 10, 160, 159, 160, 224, 406, 408, 407, 406, 407, 405, 404, 403, 402, 406, 407]
```

2026-12-02 8 → 2027-01-01 407（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e06a0256ea67` · [字段定义](../../DATASET.md)*
