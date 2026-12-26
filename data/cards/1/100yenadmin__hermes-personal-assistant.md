# 100yenadmin/hermes-personal-assistant

⭐ 403 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**Hermes agent 的个人助理插件：代填表单停在最后一步等确认**

面向 Hermes agent 的插件，作为持久的个人事务运营层：在真实网站上代跑差事、填写表单字段，并在最终提交按钮前停下，输出包含地点、时间、价格、取消条款与所读证据的审批包，等待用户逐项确认。提供持久上下文、可重放的安全动作、工作流对账、精确动作授权与可选证据投递；覆盖日历、收件箱、家庭事务、购物与旅行等领域工作流。数据存于 SQLite 账本，电话呼叫为回环模拟，尚未在真实账户上完成过一次实际预订。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在真实站点代填表单，提交前输出审批包并停止等待用户确认
- 精确动作授权：将工具调用绑定到完整参数与可信运行时身份
- 持久化 SQLite 账本记录行程、动作回执、对账状态与证据
- 安全默认：安装即不启用任何 provider 动作，可选功能需单独配置

## 适用场景

- 让 agent 在餐厅或服务网站准备好预订，最后一步由本人点击确认
- 跨会话跟踪未完成的差事、回执与过期的待办
- 管理日历、收件箱跟进、家庭事务与购物等日常运营流程

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps
> L33: conversations and workflows without replacing Hermes's provider tools,
> L56: - **Exact-action authorization:** an explicitly scoped PA workflow can bind one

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ac38994162f` · [字段定义](../../DATASET.md)*
