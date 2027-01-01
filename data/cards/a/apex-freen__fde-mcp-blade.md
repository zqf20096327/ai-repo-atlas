# apex-freen/fde-mcp-blade

⭐ 12 · Vue · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/apex-freen/fde-mcp-blade) · [官网](https://fde.agent-plat.com) · 个人维护 · 中文 README

**部署在客户内网的统一 MCP 工具接入与治理网关**

面向 FDE 与系统集成商的部署型工具接入与治理中枢：把飞书、企业微信、钉钉、内网 API 通过插件机制转换为 MCP 工具，供各平台 AI agent 在权限与审计约束下调用。安全机制包括五层防护、4 级风险分级、高风险人工审批、凭证入 Vault 不下发给 agent、PII 默认脱敏；操作/授权/令牌/登录全链路审计可回放导出。README 声明其不做推理编排、不托管 LLM，栈为 Docker + MariaDB，数据不出内网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 MCP 入口，OpenAPI 转 MCP 内置，令牌级工具范围控制
- 五层安全（认证/授权/过期/防绕过/限流）+ 4 级风险分级 + 高风险人工审批
- 插件即接入：service_plugins/ 拷贝即装载，凭证存于 Plugin Vault
- 操作/授权/令牌/登录审计全记录，可回放导出

## 适用场景

- 为客户的内网系统提供 AI agent 可调用的统一 MCP 工具入口
- 交付场景下让 agent 回答常见问题并留审计记录
- 通过插件把飞书/企微/钉钉/内网 API 安全暴露给 agent
- 需要凭证不暴露给 agent、敏感字段脱敏的企业环境

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The agent access development & governance foundation you deploy inside your customer's data center — an intranet A
> L18: Other platforms make AI smarter; Blade makes AI *enter your company safely and stay accountable*. It does no reason
> L25: |🧩 **Broadly connectable**|Standard MCP — overseas: Codex / Claude; CN: WorkBuddy / TRAE / ERNIE / Kimi / Dify and 

## 星数曲线

```mermaid
xychart-beta
    title "apex-freen/fde-mcp-blade 星数(近 5 点)"
    x-axis ["2026-10-19", "2026-12-19", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 13
    line [3, 10, 11, 12, 12]
```

2026-10-19 3 → 2027-01-01 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `54ed779d20fa` · [字段定义](../../DATASET.md)*
