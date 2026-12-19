# navels/neal

⭐ 30 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/navels/neal) · 个人维护

**多角色协作的计划驱动编码 agent 循环 CLI**

neal 是一个本地命令行工具，将用户撰写的计划文档通过 planner/reviewer 循环细化为可人工审查的执行计划与 scope，再由 coder/reviewer 循环逐个执行，最后做整体审查。三个角色分别配置不同的 provider 与模型（如 Codex 编码、Claude 审查），reviewer 角色只读并在各适配器中强制沙箱。运行状态与产物记录在 `.neal/` 目录下，支持 `neal resume` 续跑中断任务，coder 每个 scope 使用全新上下文以避免漂移。要求 Node.js >= 22 与 Git >= 2.30。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner/coder/reviewer 三角色独立配置，可跨供应商混搭模型
- reviewer 只读：通过 OS 沙箱、SDK 工具白名单或受限工具集强制执行
- neal compat 对任意 OpenAI 兼容模型做全循环测试并输出 PASS/FAIL 白名单
- 运行产物存于 .neal/，崩溃后可 resume 续跑

## 适用场景

- 把一份功能计划交给多角色 agent 循环落地成代码提交
- 让不同供应商的模型互相做对抗式代码审查
- 在 CLI/CI 中以稳定退出码与 JSON 状态驱动自动化编码流程

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: neal is a local planner/coder/reviewer loop for your repo. You write a plan, and neal's planner/reviewer loop turns
> L125: neal uses separate providers for the planner, coder, and reviewer roles. `neal

## 星数曲线

```mermaid
xychart-beta
    title "navels/neal 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b1c91d5b2e43` · [字段定义](../../DATASET.md)*
