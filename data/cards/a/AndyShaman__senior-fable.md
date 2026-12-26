# AndyShaman/senior-fable

⭐ 29 · MIT · 推送 2026-10-29 · [GitHub](https://github.com/AndyShaman/senior-fable) · [官网](https://ai-handler.com/#senior-fable) · 个人维护

**Claude Code 插件：贵模型做决策，便宜子代理干活省 token**

Senior Fable 是一个 Claude Code 插件，将顶层会话模型设为 tech lead，负责任务分解、架构与最终综合，把常规编码路由给 implementer、机械工作给 worker、长调查给只读 investigator，完成的工作由独立 reviewer 审查。核心机制包括 writer–verifier 分离、盲审、规范携带用户原话、子代理独立上下文窗口、effort 分级与名单可经 CLAUDE.md 覆盖。要求会话运行顶层模型，通过插件市场命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- orchestrator–worker 模式：子代理独立上下文，只返回结论
- writer–verifier 分离与盲审机制，reviewer 无文件编辑权限
- 角色名单可经 CLAUDE.md 覆盖，effort 可按角色设置
- prompt cache TTL 内复用运行中代理

## 适用场景

- 在 Claude Code 中减少顶层模型的 token 消耗
- 让调查和审查在独立上下文中进行避免污染主对话
- 跨模型家族获得独立审查意见

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Claude Code plugin
> L9: **Senior Fable** is a Claude Code plugin that turns your top-tier session model into a **tech lead**: it keeps decom

## 星数曲线

```mermaid
xychart-beta
    title "AndyShaman/senior-fable 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 29]
```

2026-11-27 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `75cee89b33f8` · [字段定义](../../DATASET.md)*
