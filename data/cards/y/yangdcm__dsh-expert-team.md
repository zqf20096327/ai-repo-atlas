# yangdcm/dsh-expert-team

⭐ 26 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yangdcm/dsh-expert-team) · [官网](https://dsh-plugin.org/zh/plugins/yangdcm/dsh-expert-team) · 个人维护 · 中文 README

**给中小团队/接单者的多角色 agent 团队插件**

装在 DeepSeek Harness（dsh web）上的多智能体编排插件：一条 `/team` 命令拉起产品、架构、调研、UI/UX、前后端、数据、安全、评审、测试、运维、文档 12 个角色 subagent，按 9 阶段门控流水线交付，实现者直接修改用户工作区代码，过程落盘为 SPEC/PLAN/REVIEW 等工件。质量门禁由插件代码强制（规格边界未填不放行、qa/reviewer 独立裁决），任务按依赖 DAG 并行并带返工闭环。零运行时依赖，要求宿主 dsh ≥ 0.2.2-rc.1、Node.js ≥ 24.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个角色 subagent 各带独立人设与工具边界，仅实现者角色修改代码
- 9 阶段门控流水线：规格评审硬门 + 方案确认门，由插件代码强制拦截
- 任务按依赖 DAG 并行推进，失败触发 repair 与独立复验的返工闭环
- 过程工件落盘可复核，支持常驻团队跨会话恢复与 /team learn 经验蒸馏

## 适用场景

- 一句话目标直接生成带登录的支付模块等完整功能代码
- 个人接单/外包交付时让多角色团队推进并留痕
- 长任务需要独立评审与测试角色把关质量

## 场景标签

`多智能体` `代码生成` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: 装在 DeepSeek Harness 上的 dsh 插件：**零运行时依赖、无构建步骤、无安装钩子**。
> L86: > dsh 插件 · DeepSeek Harness 多智能体（multi-agent）编排器：角色化 subagent 团队 · 依赖 DAG 并行 · 阶段门控 · 质量门禁 · 工件留痕。
> L313: **它到底是什么？** 一个装在本机 `dsh` 上的插件：`/team <一句话目标>` 会拉起一支 12 角色的 subagent 团队（产品 / 架构 / 调研 / UI / 前后端 / 数据 / 安全 / 评审 / 测试

## 星数曲线

```mermaid
xychart-beta
    title "yangdcm/dsh-expert-team 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 27
    line [19, 20, 21, 22, 24, 25, 26, 26]
```

2026-11-20 19 → 2026-12-19 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `812b6d86bf8f` · [字段定义](../../DATASET.md)*
