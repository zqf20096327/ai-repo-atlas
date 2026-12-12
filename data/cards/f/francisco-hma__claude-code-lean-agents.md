# francisco-hma/claude-code-lean-agents

⭐ 5 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/francisco-hma/claude-code-lean-agents) · 个人维护

**Claude Code 插件：按角色分配模型以降低编码配额消耗**

面向使用 Claude Code 进行代理式开发的用户，通过五个机制降低每行代码的配额开销：按角色分配模型（Opus 规划、Sonnet 构建、Haiku 检索、Codex 独立审查）、八字段书面任务契约、按风险分级的审查策略、分层上下文加载以维持提示缓存，以及不依赖模型的机械门禁。基于 Superpowers 与 Codex 插件构建，无路由器/代理/服务器。作者自述数据为单项目 n=1 前后对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按角色分配模型：Opus 规划/决策，Sonnet 构建，Haiku 探索
- 八字段书面任务契约与 DONE/BLOCKED/NEEDS_CONTEXT 结项报告
- Codex 按风险分级审查，无 Codex 时回退 Superpowers 审查者
- 机械门禁 gate.mjs 校验允许文件、提交状态与项目检查命令

## 适用场景

- 让 Claude Code 订阅配额支撑更多代理式开发任务
- 多代理协作开发中为每类工作匹配合适的模型
- 需要独立审查者核查代理生成代码的项目流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Claude Code plugin
> L20: Lean Agents is a Claude Code plugin that makes agentic development cheaper without making it sloppier. It does not 

## 星数曲线

```mermaid
xychart-beta
    title "francisco-hma/claude-code-lean-agents 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `40d0bcf506a8` · [字段定义](../../DATASET.md)*
