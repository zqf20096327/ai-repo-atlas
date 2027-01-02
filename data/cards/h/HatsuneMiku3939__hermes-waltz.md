# HatsuneMiku3939/hermes-waltz

⭐ 38 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/HatsuneMiku3939/hermes-waltz) · [官网](https://hatsunemiku3939.github.io/hermes-waltz/) · 个人维护

**Hermes Agent 的默认静默个人助理插件：定时轮询收件源并分类处理**

面向 Hermes Agent 的插件，按计划轮询已连接的收件源（Gmail、Google Calendar、Google Tasks、Linear、Notion 及自定义 MCP/plugin 工具）。无变化时零 LLM 调用、零消息；有新条目时按路径处理：静默跳过、执行预授权动作、按 lead time 延迟提醒，或在已绑定的 Discord/Telegram/Webapp/CLI 渠道提问。提供每日简报选项、SQLite 状态存储、安静时段、分诊规则与预览沙盒。安装方式为 git clone 到插件目录并经 hermes CLI 启用，要求 Hermes Agent ≥ 0.22.6（Python 3.11+）及至少一个已连接渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时轮询多收件源，无变化时零 LLM 调用与零消息
- 支持静默、预授权动作、延迟提醒、渠道提问四种分诊路径
- 注册 9 个工具，提供运行轨迹检查与零写入的分诊预览沙盒
- 聊天与 Webapp 侧边栏双路径实时配置，写 SQLite 即刻生效

## 适用场景

- 自动归档收据邮件、清理 FYI 邮件而不打扰聊天
- 为日程和任务设置提前提醒与每日简报
- 把 Discord/Telegram 渠道绑定为个人助理入口
- 接入自定义 MCP 只读工具扩展收件源

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: A quiet-by-default personal assistant plugin for Hermes Agent.
> L13: Hermes provides the reasoning, tools, connectors, and approval policy. Your workspace provides memory and skills. W

## 星数曲线

```mermaid
xychart-beta
    title "HatsuneMiku3939/hermes-waltz 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 36
    line [28, 32, 35, 35]
```

2026-12-28 28 → 2027-01-02 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3bbbd82bd5df` · [字段定义](../../DATASET.md)*
