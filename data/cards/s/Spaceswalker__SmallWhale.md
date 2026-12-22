# Spaceswalker/SmallWhale

⭐ 114 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Spaceswalker/SmallWhale) · 个人维护 · 中文 README

**QQ 平台上带长期记忆与主动消息的 AI 陪伴角色工程**

一套可复现的 QQ AI 陪伴角色部署工程：记忆内核（日记/摘要/原始三层留存、BM25F+中文嵌入混合检索、预算注入）、事件驱动的情绪状态、带概率门与静音时段的主动消息梯子，以及三段式工具层（模型只出 JSON 计划，执行器持白名单、受保护目录与人工审批）。本仓库不打包 AstrBot 与 NapCat，用户需自行安装上游并登录 QQ、填入 OpenAI 兼容的 LLM key。文档按 quickstart 设计为可交给编码 agent 逐步执行。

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

- 三层记忆（日记/摘要/原始）与 BM25F+中文嵌入混合检索、预算注入
- 无记录即答不记得，不编造；两层语言过滤器剥离模板化 bot 语句
- 主动消息线索梯：未竟之事→时间→情绪，经概率门与静音时段
- 工具层三道门：白名单、受保护系统目录、人工审批，删除默认拒绝

## 适用场景

- 在 QQ 私聊/群聊里运行一个有人设、有长期记忆的陪伴角色
- 让角色在合适时机主动发一条消息而非定时骚扰
- 让角色在审批门控下查看屏幕、读写本地文件
- 交给编码 agent 按 quickstart 文档自动完成部署

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: **What this is.** XiaoJing is not a boxed application you double-click. It is a reproducible engineering setup: a c
> L24: **Why it feels different.** Most "AI companion" projects stop at a system prompt. This one treats memory as a first
> L50: - Private and group chats, short and colloquial; personality comes from your own persona — the plugins only make su

## 星数曲线

```mermaid
xychart-beta
    title "Spaceswalker/SmallWhale 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 27 --> 130
    line [35, 45, 60, 77, 90, 122, 114, 112, 113, 114]
```

2026-11-26 35 → 2026-12-22 114（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `47d7316a1c2f` · [字段定义](../../DATASET.md)*
