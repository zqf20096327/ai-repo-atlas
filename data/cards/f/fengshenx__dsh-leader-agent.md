# fengshenx/dsh-leader-agent

⭐ 39 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/fengshenx/dsh-leader-agent) · [官网](https://fengshenx.github.io/dsh-leader-agent/) · 个人维护 · 中文 README

**给开发者并行编排多个编码 Agent 的 Leader/Worker 插件**

DeepSeek Harness（dsh）的 leader/worker 编排插件：Leader 会话拆卡、派工、验收并组织审查，worker 以常驻会话在后台执行并自动回报，任务以看板（列表/线路图两种视图）按项目组织。行为由宿主工具面裁剪与轮次结算机制保证；编排规则写在 LEADER.md/SLOTS.md 两份文件中。支持按任务选模型与 effort，多项目各绑一个 Leader。限制包括需长驻宿主、不能强杀 worker、客户端与宿主版本耦合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Leader 拆卡、派工、盯完成、收产物、组织审查的完整编排流程
- worker 超时自动触发巡查提醒，完成由机制结算并自动回报
- 工作/炫酷两种看板呈现，可下钻 worker 会话
- 编排规则写进 LEADER.md/SLOTS.md，改文件即改行为

## 适用场景

- 一人并行推进 10 个 feature 的开发与 Review
- 把 PR 交给 Leader 接手后续 Review 与修 Bug
- 多项目场景下每个项目各绑一个 Leader 集中管理任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: > DeepSeek Harness（dsh）的 leader / 执行者编排 bundle。Leader 拆解、派工、盯完成、收产物、组织审查；worker 在后台各自干活、完成自动回报，任务事实落进按项目组织的看板。一人一个 
> L105: - **身份决定工具面**：Leader 拿得到 `spawn_worker` / `message_worker`，worker 拿不到；工具面在会话创建时由宿主裁剪，不是靠提示词约束模型。

## 星数曲线

```mermaid
xychart-beta
    title "fengshenx/dsh-leader-agent 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 22 --> 40
    line [24, 23, 29, 33, 36, 37, 39, 39]
```

2026-11-20 24 → 2026-12-08 39（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8ab27e5a9782` · [字段定义](../../DATASET.md)*
