# marcusquinn/aidevops

⭐ 481 · Shell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**OpenCode 插件框架：把 AI 编码任务管到可验证交付**

aidevops.sh 是 OpenCode 插件与 DevOps 框架，将意图到验证结果的流程组织为共享工作系统：17 个主 agent、2,250+ 子 agent、110+ 斜杠命令、2,218 个辅助脚本；提供模型路由、Git 安全工作流、证据留存、Pulse 定时无人工调度、机密管理与审计。经 Homebrew 或 npm 全局安装，部署 agent 到 ~/.aidevops/ 并配置 OpenCode 运行时；Claude Code 与 Codex CLI 也可作为交互运行时。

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

- 17 主 agent / 2,250+ 子 agent / 111 斜杠命令的结构化 agent 体系
- 模型路由按 simple/standard/thinking 工作负载分层，provider-neutral
- Pulse 每 2 分钟调度 headless worker，按仓库 pulse 标记分发
- 机密管理、提示注入防御、操作验证与审计轨迹

## 适用场景

- 让 AI agent 按证据门控完成从实现到 PR 的完整交付
- 为多个仓库配置无人值守的定时任务与 worker 调度
- 把机密与受保护数据隔离在聊天和 Git 之外

## 场景标签

`编码 Agent` `模型网关` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L167: - **Recommended runtime:** OpenCode; Claude Code and Codex CLI are supported interactive runtimes

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 415 --> 487
    line [435, 421, 441, 445, 451, 452, 454, 455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 481]
```

2026-11-02 435 → 2026-12-05 481（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4138ee5c3e98` · [字段定义](../../DATASET.md)*
