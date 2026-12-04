# NickCharlie/astrbot_plugin_self_learning

⭐ 474 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/NickCharlie/astrbot_plugin_self_learning) · 个人维护 · 中文 README

**AstrBot 插件：让聊天机器人学习群聊风格与社交关系**

以 AstrBot 插件形式运行，在消息进入、回复发送后、LLM 请求前三个环节介入：采集群聊消息学习表达风格与黑话，学习结果经审查队列批准后注入 LLM 上下文；同时维护社交关系、好感度、记忆与知识图谱，并提供独立 WebUI（端口 7833）与内嵌面板做审查、监控和配置。依赖 PostgreSQL（默认）/SQLite/MySQL，依赖安装需在 WebUI 手动确认，Provider 未配置时 LLM 功能降级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 学习结果经审查队列批准、拒绝、回滚后才应用
- 在 on_llm_request 阶段注入社交、黑话、记忆与 few-shot
- 支持 SQLite/MySQL/PostgreSQL 三种数据库与自动建表迁移
- 独立 WebUI 与内嵌面板双套管理界面，共 14 个路由

## 适用场景

- 让 QQ 群聊机器人逐步学习群内表达方式与黑话
- 管理机器人的人格演化与好感度社交数据
- 与 LivingMemory、Group Chat Plus 等插件组合分工

## 场景标签

`聊天机器人` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 让 AstrBot 在群聊中持续采集、学习、审查并注入上下文，使 Bot 逐步具备表达风格、群组黑话、社交关系、长期记忆和人格演化能力。
> L58: 插件不会直接替换 AstrBot 的回复逻辑。它在消息进入、Bot 回复发送后、下一次 LLM 请求前这三个位置增强 AstrBot。
> L54: |LLM 请求注入|在 `on_llm_request` 阶段注入社交、黑话、记忆、few-shot 和临时人格增量|

## 星数曲线

```mermaid
xychart-beta
    title "NickCharlie/astrbot_plugin_self_learning 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 425 --> 478
    line [450, 451, 429, 455, 458, 461, 462, 464, 465, 466, 468, 470, 471, 474, 474]
```

2026-11-01 450 → 2026-12-04 474（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f18e8faf010f` · [字段定义](../../DATASET.md)*
