# marcusquinn/aidevops

⭐ 481 · Shell · MIT · 推送 2026-12-03 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向 AI 开发工作流的 agent 自动化框架与 OpenCode 插件**

aidevops.sh 是一个 OpenCode 插件与 AI DevOps 框架，将意图推进到经过验证的交付结果：包含 17 个主 agent、2,250+ 子 agent、2,218 个辅助脚本和 111 个 slash 命令，覆盖软件交付、自治运维（Pulse 调度与 worker）、知识留存、安全门控、基础设施与业务流程。通过模型路由按任务匹配能力档位，密钥与私有状态隔离于聊天与 Git 之外，重要操作需人工门控。安装后部署到 ~/.aidevops/agents/，以 CLI 命令进行状态检查与修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个主 agent、2,256 个子 agent、2,218 个辅助脚本、111 个 slash 命令的源码清单
- Pulse 每 2 分钟调度无头 worker 处理标记 auto-dispatch 的 issue
- provider-neutral 的 simple/standard/thinking 工作负载路由档位
- 密钥管理与 prompt-injection 防御、操作验证与审计追踪

## 适用场景

- 用 AI agent 从需求描述自动完成实现、验证到 PR 的全流程
- 让仓库在授权范围内 24/7 自治处理分派的任务
- 为团队建立带证据门控与知识留存的 AI 协作开发流程

## 场景标签

`编码 Agent` `工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L8: workflows, model routing, operational automation, and service integrations for
> L167: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 415 --> 487
    line [434, 435, 421, 441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481]
```

2026-11-01 434 → 2026-12-04 481（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e5ba19ef617f` · [字段定义](../../DATASET.md)*
