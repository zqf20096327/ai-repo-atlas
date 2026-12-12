# rlshaw-ml/BlastLoop

⭐ 32 · MIT · 推送 2026-11-29 · [GitHub](https://github.com/rlshaw-ml/BlastLoop) · 个人维护

**为 AI 编码代理提供的结构化流程与提示词框架**

BlastLoop 是一套供 AI 编码代理使用的工作流程：按 Blast（系统级）、Mid（子系统）、Inner（局部单元）三个粒度分层编写代码，再按 T1 结构、T2 缺陷/运维、T3 对抗测试的固定顺序把关。仓库以 AGENTS.md 路由卡与 prompts/ 目录下的可加载提示词形式提供，含 grill 有限提问、可选冷评审、T3 验证者与覆盖台账等机制。使用方式为将仓库克隆进目标项目并让代理读取 AGENTS.md。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层代码粒度（Blast/Mid/Inner）与对应可加载提示词
- T1→T2→T3 固定顺序测试循环，T3 含独立验证者与覆盖台账
- grill 有限提问（最多 10 问）将决策记录写入交接包
- 结构缺陷触发 T3→T1→B/M/I→T2→T3 的重启路由规则

## 适用场景

- 团队使用 AI 编码代理时为每项变更指定明确的层级与责任人
- 在交付前对代理生成的代码按结构、缺陷、对抗三类门槛依次检查
- 为公开可达或有按请求计费的产品补充滥用经济性检查项

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: BlastLoop is Ross Shaw's practical coding framework for AI agents: **Blast**, **Mid**, and **Inner** write code at d
> L15: ## Use BlastLoop with an AI coding agent in under 5 minutes
> L17: 1. Clone this repo into the project where you want agent help.

## 星数曲线

```mermaid
xychart-beta
    title "rlshaw-ml/BlastLoop 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-13 32 → 2026-12-12 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `83e0684a6d35` · [字段定义](../../DATASET.md)*
