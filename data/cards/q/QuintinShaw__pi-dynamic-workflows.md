# QuintinShaw/pi-dynamic-workflows

⭐ 621 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/QuintinShaw/pi-dynamic-workflows) · [官网](https://quintinshaw.github.io/pi-dynamic-workflows/) · 个人维护

**给 Pi 用户的代码模式动态子代理编排扩展**

一个 Pi 包扩展：把单个请求变成由 Pi 生成的 JavaScript 编排脚本，在隔离的子代理会话间并行分发任务，按层级或指定 provider/model 路由每个任务，交叉验证结果后返回单一综合答案。提供日志式断点续跑（含编辑脚本续跑）、git worktree 隔离、token 与成本计量、/workflows 交互面板，以及 deep-research、adversarial-review 等 5 个内置模式与 /ultracode 常驻模式。通过 npm 以 pi install 安装，需已有 Pi 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单脚本编排最多 16 并发/1000 总数子代理，按 tier 或指定 provider/model 路由
- 日志式 resume：中断后重放已完成代理，支持编辑后续跑
- git worktree 隔离使并行代理在不同分支上编辑
- verify/judgePanel/loopUntilDry/completenessCheck 等可组合质检模式

## 适用场景

- 对整个 src/routes/ 做缺权限校验的代码库级审计
- 大重构任务拆给多个并行代理分别处理
- 带来源核验的深度研究问题调研
- 多视角代码评审与对抗式审查

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Pi package
> L11: Turn one request into a JavaScript orchestration script that fans work out across isolated subagents, routes each t
> L37: 1. **Orchestrate** — Pi writes a deterministic JavaScript workflow with `agent()`, `parallel()`, `pipeline()`, and 

## 星数曲线

```mermaid
xychart-beta
    title "QuintinShaw/pi-dynamic-workflows 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 593 --> 624
    line [596, 597, 595, 596, 602, 604, 605, 606, 605, 608, 611, 612, 611, 612, 615, 619, 621, 622, 621, 620, 621, 621]
```

2026-11-20 596 → 2026-12-19 621（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1f32d1de0a31` · [字段定义](../../DATASET.md)*
