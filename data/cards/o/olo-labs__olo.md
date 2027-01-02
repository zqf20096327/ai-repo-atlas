# olo-labs/olo

⭐ 13 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/olo-labs/olo) · [官网](https://ololabs.org/) · 组织维护

**自托管 AI agent 编排与受治理的工具执行平台**

OLO 由编排与工具治理两部分组成：Orchestration 运行配置了 agent、模型与触发器的 bot；ToolGate 控制哪些身份可在哪些设备与资源上使用哪些工具，控制台提供编排、访问审查与执行历史。架构上 Control 负责授权与租户状态，Gateway 认证路由，Executor 在授权下执行受保护操作。本地部署含三个核心服务（Gateway/Control/控制台+SQLite、LangGraph 运行时、Device），支持 .olo 便携 bot 包导入导出、MCP 服务器接入与审计追踪。当前为 beta，生产环境需外部身份、数据库、TLS 与密钥托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 身份-设备-资源的工具执行授权与执行历史审计
- .olo 便携 bot 包的导入导出与就绪检查发布
- 集成 LangGraph 运行时，支持多 agent 运行与工作流追踪
- 支持 MCP 服务器接入与签名包设备分发

## 适用场景

- 自托管运行带摘要、事件分析等功能的 agent bot
- 对企业内部 agent 的工具调用做身份授权与审计
- 通过文件/日志 watcher 触发自动化工作流
- 多 agent 协作场景（如事件评估与交接）

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: Open-source, self-hosted orchestration and governed tool execution for AI agents.
> L9: **OLO Orchestration** runs bots with configured agents, models and triggers.
> L10: **OLO ToolGate** controls which identities may use which tools, on which devices

## 星数曲线

```mermaid
xychart-beta
    title "olo-labs/olo 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-14 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `f00ebc6558f1` · [字段定义](../../DATASET.md)*
