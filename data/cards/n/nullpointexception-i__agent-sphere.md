# nullpointexception-i/agent-sphere

⭐ 82 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nullpointexception-i/agent-sphere) · [官网](https://as.buukle.top) · 组织维护 · 中文 README

**企业级 AI Agent 托管与编排平台：配置一次，多端交付**

基于 Java 21 / Spring Boot 3.4 的多租户 Agent 平台，将 LLM、工具、浏览器、记忆与模型路由打包为可配置的 Agent 实例。运行时提供单 Agent 循环、L2 工具审批、任务三阶段执行（执行/结构化抽取/失败重精炼）、supervisor 主导的多 Agent 协作（Super Agent 数字员工）与 ACP 云-本地连接。能力供给覆盖 MCP/Skill/CLI/内置工具，两级 Hub 供发现与安装；交付面包括聊天控制台、应用场景、嵌入式 widget、Chrome 扩展与桌面端本地工具。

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

- 实例级配置：模型路由、运行策略、循环预算与记忆治理
- MCP/Skill/CLI 能力 Hub（PLATFORM/ENTERPRISE 两级发布与安装）
- Super Agent 路由实例 + 工作实例 + 渠道绑定的多 Agent 协作
- 任务 API 三阶段执行、cron 周期任务与回调/轮询交付

## 适用场景

- 团队把已配置的 Agent 通过聊天、应用场景与任务 API 交付给业务系统
- 通过 IM/数字员工渠道让 Super Agent 路由并执行跨渠道工作
- 在平台/租户两级管理能力发布、权限与审计

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: AgentSphere is a multi-tenant **agent hosting, application packaging and collaboration platform**, not a single age
> L122: Capabilities come from MCP servers, Skills, CLI commands, builtin tools (Java SPI) and desktop local tools. MCP/Sk
> L63: |Core value|Let teams configure an agent once and deliver it through chat, application scenes, collaboration, tasks

## 星数曲线

```mermaid
xychart-beta
    title "nullpointexception-i/agent-sphere 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 75 --> 83
    line [78, 76, 79, 80, 81, 82, 82]
```

2026-12-04 78 → 2027-01-02 82（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `44b68e40ec88` · [字段定义](../../DATASET.md)*
