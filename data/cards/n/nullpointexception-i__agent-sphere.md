# nullpointexception-i/agent-sphere

⭐ 81 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nullpointexception-i/agent-sphere) · [官网](https://as.buukle.top) · 个人维护 · 中文 README

**企业级 AI Agent 托管与编排平台：配置即交付多形态应用**

基于 Java 21/Spring Boot 3.4 的多租户 agent 托管、应用打包与协作平台，以 agent 实例为配置单元，将 LLM、工具、浏览器、记忆与模型路由打包为可配置实例，经聊天控制台、应用场景、任务/补全 API、嵌入式 widget、Chrome 扩展与本地桌面工具交付。能力来源覆盖 MCP/Skill/CLI/builtin/本地工具，支持两级 Hub 发布安装、L2 工具审批、Supervisor 型 Super Agent 路由、IM 协作及多 provider 故障转移。运行依赖 PostgreSQL 16 与 Redis 7，前端基于 React 19，可部署于 k3s。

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

- 实例级配置：prompt、模型路由、运行策略、循环预算与记忆绑定
- MCP/Skill/CLI 两级 Hub（PLATFORM/ENTERPRISE）发布、关注与安装
- 任务三阶段执行（execute→结构化抽取→schema 失败重整）与 cron 定时自动化
- Super Agent 由 Router+Worker 实例与渠道绑定组成，回投 IM 等渠道

## 适用场景

- 企业配置一次 agent 并经聊天、应用场景、任务 API 多端交付
- 通过 MCP/Skill/CLI Hub 沉淀和分发团队能力
- 用 Super Agent 作为数字员工接入 IM 与外部渠道
- 外部业务系统经任务/补全 API 提交阶段性任务并回调取回结果

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L23: > Package LLM + tools + browser + memory + model routing into a configurable **Agent instance**, and expose it thro
> L63: |Core value|Let teams configure an agent once and deliver it through chat, application scenes, collaboration, tasks

## 星数曲线

```mermaid
xychart-beta
    title "nullpointexception-i/agent-sphere 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 75 --> 82
    line [78, 76, 79, 80, 81, 81]
```

2026-11-27 78 → 2026-12-26 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3a8012372878` · [字段定义](../../DATASET.md)*
