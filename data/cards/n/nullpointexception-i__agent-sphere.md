# nullpointexception-i/agent-sphere

⭐ 78 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nullpointexception-i/agent-sphere) · [官网](https://as.buukle.top) · 个人维护 · 中文 README

**面向企业团队的 Java Agent 托管平台：配置化构建与运行智能体**

以 Java 21/Spring Boot 3.4 构建的 agent 托管平台，将 LLM、工具、浏览器操作、记忆与模型路由打包为可配置的 Agent 实例，提供会话式、任务式与能力式三种交付形态，并包含 Router+Worker 组成的数字员工（Super Agent）产品面。机制上支持 MCP 工具调用、OpenAI 兼容流式输出、多供应商故障切换、SSE 流恢复、上下文压缩与消息通道幂等投递。部署依赖 PostgreSQL 16 与 Redis 7，面向平台管理员、运营开发者、终端用户与外部业务系统。README 明确不做模型训练、可视化 DAG 编排与 SaaS 计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 实例、能力、模型路由三者解耦的托管平台架构
- MCP（Streamable HTTP）工具接入与真实浏览器操作（Chrome MV3 扩展）
- 多 LLM 供应商故障切换与路由回退（ProviderStrategy）
- 任务挂起/恢复、CAS 认领与 outbound outbox 幂等投递

## 适用场景

- 业务团队不写代码即可配置出能查数据、调 API、操作网页的智能体
- 通过 IM/Webhook 渠道接入数字员工处理消息与工单
- 外部业务系统以任务提交+回调方式调用一次性能力补全
- 企业内统一管理 Agent 实例、技能市场与模型路由

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: > Package LLM + tools + browser + memory + model routing into a **configurable Agent instance**, and expose it thro
> L25: AgentSphere is **an agent hosting platform**, not a single agent. The instance is the configuration unit, capabilit
> L186: |Outbound|LLM providers|OpenAI-compatible streaming + vendor strategy|

## 星数曲线

```mermaid
xychart-beta
    title "nullpointexception-i/agent-sphere 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 75 --> 79
    line [76, 77, 76, 78, 78]
```

2026-10-28 76 → 2026-11-30 78（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8fc49179233f` · [字段定义](../../DATASET.md)*
