# marcusquinn/aidevops

⭐ 481 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**OpenCode 插件式 AI DevOps 框架：从意图到验证交付的 agent 自动化**

以 OpenCode 插件形式分发的 AI DevOps 框架，包含 17 个主 agent、2,250+ 子 agent/技能、2,218 个辅助脚本与 111 个斜杠命令，覆盖软件交付、基础设施、业务、营销、内容与研究等领域的自动化。机制上按需加载上下文、按工作负载分层做模型路由、以证据门控约束重要操作，任务/计划/决策/证据持久化在仓库内；支持 Pulse 定时调度无头 worker 与自主任务分发。安装走 Homebrew 或 npm 全局安装，部署 agent 至 ~/.aidevops/。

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

- 17 主 agent + 2,250+ 可寻址子 agent/技能/工作流
- provider 中立的 simple/standard/thinking 工作负载分层模型路由
- Pulse 每 2 分钟调度、按 repos.json 标记分发无头 worker
- 证据门控的完整生命周期：理解→隔离→实现→验证→PR→合并

## 适用场景

- 让 AI agent 持续接管从规划到 PR 验证的软件交付流程
- 为注册仓库开启无人值守的例行任务与 worker 自动分发
- 把密钥、受保护数据隔离在聊天与 Git 之外并保留审计证据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L8: workflows, model routing, operational automation, and service integrations for
> L167: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 415 --> 487
    line [421, 441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 481]
```

2026-11-06 421 → 2026-12-06 481（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0b9e7a55c737` · [字段定义](../../DATASET.md)*
