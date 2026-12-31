# bcgov/crow

⭐ 13 · PowerShell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bcgov/crow) · 组织维护

**面向开发者的 agentic 软件开发 agent 与技能包**

CROW（Continuous Remediation & Optimization Workflows）是一组面向 agentic 软件开发的 agents 与 skills 公共包，覆盖棕地架构、Java/.NET/PHP CI（GitHub Actions、Azure Pipelines、Jenkins）、框架与依赖维护、B.C. 政府 UX、分析设计、测试与安全审查修复等能力。通过 APM（Agent Package Manager）或 Copilot CLI 插件分发，支持 copilot/claude/codex/cursor 等客户端目标；提供 Getting Started Agent 引导选择能力，Raven Setup Agent 负责 MCP 服务器与凭据的引导式配置。README 声明其仅提供指导，不执行任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 APM 分发，支持 copilot/claude/codex/cursor 四种客户端目标
- 含 20 余个 agents（CI 流水线、安全审查、遗留现代化、数据架构等）与配套 skills
- Raven Setup Agent 引导配置 MCP 服务器、凭据存储与版本验证
- Getting Started Agent 仅生成可复制提示词，不执行任务

## 适用场景

- 为 Java/.NET/PHP 项目评估与搭建多平台 CI 流水线
- 组织多 agent 协作完成安全修复或遗留系统现代化
- 按 B.C. Design System 与 WCAG 2.2 AA 规范做 UX 设计
- 为 Oracle/SQL Server/PostgreSQL 等做数据架构文档与建模

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: CROW is a public package of agents and skills for agentic software
> L10: Crow is distributed through the [Agent Package Manager (APM)][APM] and as a
> L41: Replace `copilot` with `claude`, `codex`, or `cursor` for another client.

## 星数曲线

```mermaid
xychart-beta
    title "bcgov/crow 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bff0e086a990` · [字段定义](../../DATASET.md)*
