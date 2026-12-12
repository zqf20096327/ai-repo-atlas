# Ricardozm2020/MeLi

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Ricardozm2020/MeLi) · 个人维护 · 中文 README

**本地优先的个人 AI agent：隐私网关+可查记忆+E2EE 消息**

开源、本地优先的个人 AI agent：核心为上下文网关，按 public/personal/sensitive/secret 四级敏感度过滤交给 Claude Code、Codex 等外部 agent 的上下文，敏感项需用户批准、secret 不出本机，每次披露写入审计日志；记忆可查看/编辑/删除并带来源；内置基于 Matrix 的消息系统，人与 agent 同房间协作。通用 agent 能力来自 nanobot。项目处于早期阶段，尚未可用于日常使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 上下文网关：按任务与敏感度打包最小上下文，含审批流与审计日志
- 可检视记忆：可查看、编辑、删除，本地 SQLite 存储并 AES-256-GCM 加密
- 基于 Matrix 的内置消息系统，人与外部 agent 同房间协作
- 通过 ACP 接口（POST /v1/delegations/run）委派任务给外部 agent

## 适用场景

- 把任务委派给 Claude Code 等 agent 时控制其可读的数据范围
- 个人数据本地保存、记忆可审查可删除的隐私型助手
- 人与多个 agent 在同一加密房间内协作沟通

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: **MeLi** is an open-source, local-first personal AI agent. It holds your data and memory, and when it hands work to
> L22: - 🛡️ **Context gateway**: every piece of data and memory has a sensitivity level (public, personal, sensitive, secr
> L15: General agent capabilities (tools, skills, scheduled tasks, model access) come from nanobot. MeLi focuses on doing 

## 星数曲线

```mermaid
xychart-beta
    title "Ricardozm2020/MeLi 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `f6ef64e47856` · [字段定义](../../DATASET.md)*
