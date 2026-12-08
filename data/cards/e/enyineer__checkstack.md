# enyineer/checkstack

⭐ 21 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/enyineer/checkstack) · [官网](https://checkstack.dev) · 个人维护

**自托管监控平台：健康检查、SLO 与告警，AI 助手与 MCP 可操作**

自托管、源码可得（Elastic License 2.0）的监控平台，覆盖健康检查（HTTP/TCP/DNS/TLS/数据库/容器等）、指标日志链路遥测（OTLP、Prometheus 抓取）、异常检测、SLO 燃烧率、事件与状态页、自动化工作流与 GitOps。架构为 N 个水平扩展 pod 加单一 PostgreSQL，端到端插件扩展。内置 AI 助手与 MCP 服务端共享同一工具注册表，代理的每次调用以登录用户权限执行，变更以草稿校验并经摘要/diff 批准。当前处于 beta，Docker Compose 快速启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 AI 助手与 MCP 服务端共享工具注册表，具备与 UI 同级的操作能力
- 依赖感知的 SLO：上游故障不消耗错误预算，燃烧率告警接入自动化
- 健康检查、遥测、事件、状态页、GitOps、RBAC/ReBAC 一体化
- 文档发布为 llms.txt，支持由编码代理完成安装部署

## 适用场景

- 自托管监控网站与服务的健康状态并管理 SLO
- 让 Claude Code 等 MCP 客户端代为搭建仪表盘和处理事件
- 跨区域/私有网络通过 satellite 代理执行检查

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: Checkstack is a self-hosted, source-available monitoring platform. It runs health checks, ingests your metrics, log
> L23: - **🤖 Full AI parity.** The built-in AI assistant and the MCP server expose one shared tool registry, so an agent c

## 星数曲线

```mermaid
xychart-beta
    title "enyineer/checkstack 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-07 21 → 2026-12-08 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6f2bd3ebf756` · [字段定义](../../DATASET.md)*
