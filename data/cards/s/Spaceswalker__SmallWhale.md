# Spaceswalker/SmallWhale

⭐ 114 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Spaceswalker/SmallWhale) · 个人维护 · 中文 README

**QQ 平台的 AI 陪伴角色工程：长期记忆、主动消息、本地工具层**

一套可复现的 QQ AI 陪伴角色部署工程：自研记忆核心（写入过滤、日记/摘要/原始三层存储、BM25F+中文嵌入混合检索、按预算注入上下文）、事件驱动的情绪状态机、按概率门控与静音时段触发的主动消息，以及带允许清单与人工审批的工具层（读屏、读写文件，删除默认拒绝）。运行于用户自装的 AstrBot 与 NapCat 之上，通过 PowerShell 脚本按固定端口启动并守护整条链路。需自备 QQ 账号、人设文本与 OpenAI 兼容 LLM key；参数针对作者个人环境调优。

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

- 三层记忆（日记/摘要/原始）+ BM25F 与中文嵌入混合检索、预算注入
- 主动消息提示阶梯：未完成事项/时间/情绪，带概率门与静音时段
- 三道门工具层：模型仅输出 JSON 计划，执行器管允许清单与人工审批
- 全本地运行：固定端口、单脚本启动、看门狗自恢复，无云服务依赖

## 适用场景

- 在 QQ 私聊/群聊中部署一个有长期记忆的陪伴角色
- 让角色能主动发消息但不沦为定时打扰
- 给角色挂上受控的本地文件/读屏工具能力

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **What this repo is — and what it is not.** Everything in this repository is our own work: a rewritten memory core,
> L20: **The core of this project is the layer we wrote ourselves** — the memory core, the mood and proactive engines, the
> L92: - A working LLM API (any OpenAI-compatible endpoint) configured as an AstrBot provider

## 星数曲线

```mermaid
xychart-beta
    title "Spaceswalker/SmallWhale 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-17"]
    y-axis "stars" 27 --> 130
    line [35, 45, 60, 77, 90, 122, 114, 114]
```

2026-11-26 35 → 2026-12-17 114（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7288d5cf007d` · [字段定义](../../DATASET.md)*
