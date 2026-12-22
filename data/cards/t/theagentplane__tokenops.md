# theagentplane/tokenops

⭐ 85 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**为多智能体系统提供按次运行的 token 预算治理工具**

TokenOps 为整个 agent 运行设定单一预算，在每次模型调用前检查，超支时抛出 Halt 停止运行；内置 10 条策略可配置，可通过 FastAPI 控制平面跨进程共享预算。另提供 doctor 功能：读取本地日志分析 Claude Code 等编码 agent 的用量去向，并支持 saver 省钱模式（resume guard、输出裁剪、循环守卫等）。面向构建和运营多 agent 系统的开发者，Python 3.10+（插件端 3.9+），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run 级预算在每次模型调用前强制检查（wrap_complete + Halt）
- 10 条内置策略可扩展，支持自定义策略与执行器
- 控制平面（FastAPI/A2A）跨进程共享同一预算
- 支持 9 种编码 agent 插件：Claude Code、Codex、Gemini CLI 等

## 适用场景

- 为多步 agent 工作流设置整体支出上限
- 分析 Claude Code 会话日志找出最贵的 prompt 与省钱改法
- 在仪表盘中查看每个 agent 的成本归因

## 场景标签

`多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L21: TokenOps: one budget for one whole agent run, governed before every model call. In the built-in demo, $2.03 spent i
> L41: a single budget for the whole workflow and enforces it before every step,
> L172: TokenOps runs inside nine coding agents. Each plugin reads only local logs, needs Python 3.9+ on

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-22"]
    y-axis "stars" 83 --> 86
    line [84, 85, 85]
```

2026-11-23 84 → 2026-12-22 85（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9a5d94977feb` · [字段定义](../../DATASET.md)*
