# osovv/vv-opencode

⭐ 20 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/osovv/vv-opencode) · [官网](https://www.npmjs.com/package/@osovv/vv-opencode) · 个人维护

**OpenCode 的代理开发配置层：按角色分配模型并管理长任务**

VVOC 是面向 OpenCode 的编码代理配置层（harness），以插件与 CLI 形式提供。机制包括：按角色（reviewer/worker 等）分配不同模型而不改动提示词与工作流、vv-worker 与 vv-reviewer 的委派与独立检查分工、通过 state.md 保存任务状态以支持刷新会话后继续长任务、编辑工具与模型匹配、以及 Guardian 对低风险操作的自动审批。依赖 Bun 与 OpenCode >=2.5.1 <3.0.0，支持全局或项目级安装。README 明确提示其不过滤敏感信息，部分功能可能产生 API 费用。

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

- 按角色分配模型，更换模型或提供商无需重建工作流
- state.md 记录任务状态，支持长任务刷新与继续，并保留缓存前缀
- vv-worker 委派执行、vv-reviewer 独立检查的分工机制
- Guardian 自动审批低风险操作，vvoc doctor 做安装自检

## 适用场景

- 在多模型间切换代码评审/实现角色而不改动提示词
- 跨机器或跨提供商迁移代理配置
- 长时间开发任务中刷新会话并保留决策上下文

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Switch models without rebuilding your workflow.** VVOC is an opinionated, provider-agnostic coding agent harness f
> L27: For a new global installation of the release candidate, use Bun and stable OpenCode `>=2.5.1 <3.0.0`. Compare `open

## 星数曲线

```mermaid
xychart-beta
    title "osovv/vv-opencode 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-27 17 → 2026-12-26 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f608928202b6` · [字段定义](../../DATASET.md)*
