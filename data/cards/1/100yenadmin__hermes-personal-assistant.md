# 100yenadmin/hermes-personal-assistant

⭐ 406 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**Hermes 个人助理插件：代办停在最后一步待确认**

为 Hermes agent（>=0.21.1）提供的个人运营插件，在真实网站上搜索并填写表单，停在最终按钮前输出含地点、时间、价格与证据的审批包，等待用户确认后执行。提供跨会话的持久上下文、可重放安全动作、工作流对账与精确动作授权，覆盖日历、收件箱、家务、购物与旅行等领域工作流。数据存于本地 SQLite 账本；通过 hermes plugins install 安装，无需 API key 即可启动。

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

- 真实网站表单预填，停在最终按钮前输出审批包等待确认
- 持久 SQLite 账本保存动作凭据、收据与对账状态
- 精确动作授权：工具调用绑定完整参数与运行时身份
- 电话功能为回环模拟，未拨打真实号码

## 适用场景

- 让 agent 代为预订餐厅、填写预约表单并预览结果
- 管理个人日历、收件箱跟进与家庭事务
- 旅行行程的行程事实记录与后续跟进

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: hermes plugins install 100yenadmin/hermes-personal-assistant --ref 57f701e83ebb807be4d1429d7e35f02bdf5dd5d8 --enabl
> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps
> L33: conversations and workflows without replacing Hermes's provider tools,

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-personal-assistant 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 448
    line [8, 10, 160, 159, 160, 224, 406, 408, 407, 406, 407, 405, 404, 403, 402, 406, 407, 407]
```

2026-12-03 8 → 2027-01-02 407（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fa7db05eeb23` · [字段定义](../../DATASET.md)*
