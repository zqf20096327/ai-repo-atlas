# Spaceswalker/SmallWhale

⭐ 114 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Spaceswalker/SmallWhale) · 个人维护 · 中文 README

**QQ 用户的可自部署 AI 陪伴角色工程，带长期记忆**

一套可复现的工程化配置：在 AstrBot 与 NapCat 之上叠加自研记忆核心、情绪与主动消息引擎、工具桥与语言过滤，使 QQ 上的聊天机器人具备长期记忆、短句口语化人格与主动发起消息的能力。记忆采用日记/摘要/原始三层保存与 BM25F+中文嵌入混合检索，按预算注入；工具层经计划-校验-审批三道门后才执行文件操作。部署依赖用户自装 AstrBot 与 NapCat、自备 LLM key 与 QQ 账号；NapCat 上游已停止维护且无许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三层长期记忆（日记/摘要/原始）+ BM25F 与中文嵌入混合检索、预算注入
- 记录中不存在的内容会明说记不得，不编造
- 主动消息按线索阶梯排序，经概率门与静音时段控制
- 工具层三道门：JSON 计划→白名单校验→人工审批，删除默认拒绝

## 适用场景

- 在 QQ 私聊/群聊里养一个有长期记忆的 AI 陪伴角色
- 让 AI 记住日常对话内容并按事件驱动调整语气
- 通过审批机制让 AI 安全地读写本机文件

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Why it feels different.** Most "AI companion" projects stop at a system prompt. This one treats memory as a first
> L50: - Private and group chats, short and colloquial; personality comes from your own persona — the plugins only make su
> L94: - A working LLM API (any OpenAI-compatible endpoint) configured as an AstrBot provider

## 星数曲线

```mermaid
xychart-beta
    title "Spaceswalker/SmallWhale 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-18"]
    y-axis "stars" 27 --> 130
    line [35, 45, 60, 77, 90, 122, 114, 114]
```

2026-11-26 35 → 2026-12-18 114（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5517eb9db2d6` · [字段定义](../../DATASET.md)*
