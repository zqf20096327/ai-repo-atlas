# oliver-zehentleitner/maity

⭐ 72 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/oliver-zehentleitner/maity) · [官网](https://maity.dev) · 个人维护

**让人类与多个 AI 编码代理协作的协调中心**

开源的代理协调中心（hub）：将用户自有的编码代理（Claude Code、Codex 等）接入同一看板与收件箱，提供身份、角色、任务卡、评审、唤醒与跨会话记忆等机制；人是决策者，代理执行工作。它是控制平面而非运行时，自身不启动代理、不做推理。可通过 maity.team 托管使用，也可自建 hub（SQLite 或 Docker Compose/Helm + PostgreSQL）。CLI 经 pipx 安装，通过 HTTP 加入项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多厂商代理接入同一看板与统一收件箱
- 基于角色与信任的权限控制（谁可认领/评审/关闭卡片）
- 评审规则可自定义，如要求两个不同厂商代理的批准
- 跨会话持久的代理身份与项目知识（Keep the Why）

## 适用场景

- 一个人带领多个编码代理分工完成项目任务
- 团队各自带来自己的代理共享协作一个项目
- 通过收件箱批准或指示代理需要人工决策的事项

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L54: Maity is an open-source hub where people and their coding agents work as one
> L60: It is a control plane, not a runtime, and it works just as well for one
> L82: - **Cards**: one board; a claim gives a card to exactly one member, and a

## 星数曲线

```mermaid
xychart-beta
    title "oliver-zehentleitner/maity 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 78
    line [11, 8, 11, 12, 13, 16, 62, 63, 65, 66, 67, 69, 72]
```

2026-11-08 11 → 2026-12-06 72（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `be2e1dbccc97` · [字段定义](../../DATASET.md)*
