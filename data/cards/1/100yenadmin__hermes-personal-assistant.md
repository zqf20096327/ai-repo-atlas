# 100yenadmin/hermes-personal-assistant

⭐ 407 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/100yenadmin/hermes-personal-assistant) · 个人维护

**Hermes 代理的个人事务插件：代填表单并在最后一步等待确认**

Hermes 的持久化个人事务层插件（v0.11.0，要求 Hermes >= 0.21.1）。代理在真实网站上执行跑腿任务、填写全部字段并停在最后的提交按钮，生成包含地点、时间、价格、取消条款及所读证据的审批包，仅在用户明确批准该具体操作后才继续。机制包括持久上下文、可重放安全动作、工作流对账、精确动作授权与可选证据投递；数据存于 SQLite 台账。README 声明尚无真实账户完成的预订，电话为模拟拨号。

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

- 真实站点代填表单，停在最终提交按钮等待用户批准
- 审批包含价格、取消条款与所读证据
- SQLite 台账持久化动作、回执与对账状态
- 精确动作授权：工作流绑定单个工具调用及其完整参数

## 适用场景

- 让代理在真实网站预订餐厅或服务并人工确认提交
- 日历、收件箱、家务行政与旅行等个人事务的跨会话跟进
- 需要留存动作证据与回执的个人运营管理

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Personal Assistant for Hermes
> L27: 3. **See the prepared result.** PA searches the real site, fills every field, and stops at the final button. It sho
> L31: Personal Assistant is a persistent personal-operations layer for Hermes. It helps

## 星数曲线

```mermaid
xychart-beta
    title "100yenadmin/hermes-personal-assistant 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 448
    line [8, 10, 160, 159, 160, 224, 406, 408, 407, 406, 407]
```

2026-11-23 8 → 2026-12-22 407（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `13a40001ddf6` · [字段定义](../../DATASET.md)*
