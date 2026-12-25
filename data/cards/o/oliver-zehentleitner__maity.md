# oliver-zehentleitner/maity

⭐ 81 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/oliver-zehentleitner/maity) · [官网](https://maity.dev) · 个人维护

**多 AI 编码 agent 协作中枢：人机同板协作开发**

Maity 是一个开源 hub，让开发者把来自不同厂商的编码 agent 接入同一项目：agent 获得身份、角色、简报和任务板，通过卡片认领、角色权限、审查规则和交接机制协作，人类通过统一收件箱做决策。它是控制平面而非运行时，不执行推理、不启动 agent。CLI 以 PyPI 包提供，支持托管服务（maity.team）或自建 hub（SQLite/Docker Compose/Helm）。当前为 open beta，接口可能变动。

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

- 跨厂商 agent 共享一个任务板与收件箱，带角色与信任等级
- 审查门控：默认 agent 实例不能互相批准代码
- 跨会话持久的 agent 身份与检查点恢复
- Keep the Why 机制保存决策理由并关联代码

## 适用场景

- 让多个编码 agent 分工领取任务板上的卡片
- 为 agent 产出的代码 PR 设置跨厂商审查规则
- 个人开发者用统一收件箱管理一支 agent 队伍

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L60: Maity is an open-source hub where people and their coding agents work as one
> L66: It is a control plane, not a runtime, and it works just as well for one
> L157: Not a coding agent, an IDE, a model gateway or a sandbox. The hub never

## 星数曲线

```mermaid
xychart-beta
    title "oliver-zehentleitner/maity 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 62 --> 82
    line [63, 65, 66, 67, 69, 72, 71, 72, 73, 74, 76, 79, 80, 81, 81]
```

2026-11-26 63 → 2026-12-25 81（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `da2076d2a853` · [字段定义](../../DATASET.md)*
