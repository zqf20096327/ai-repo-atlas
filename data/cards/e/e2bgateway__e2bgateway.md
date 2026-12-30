# e2bgateway/e2bgateway

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/e2bgateway/e2bgateway) · [官网](https://deepwiki.com/e2bgateway/e2bgateway) · 组织维护 · 中文 README

**面向 AI agent 的 E2B 兼容沙箱网关：一套 API 接多个后端**

作为 AI agent 沙箱的抽象网关层，提供与官方 E2B 客户端协议兼容的接口，将请求透明路由到 agent-sandbox、OpenSandbox 等后端运行时。实现完整的 E2B REST API（沙箱生命周期、代码执行、命令、文件操作、端口转发、模板管理）与流式 WebSocket 通道。内置认证、限流、审计日志与 OpenTelemetry 可观测性，支持多后端动态路由、负载均衡与故障转移。Go 实现，HTTPS 证书支持热更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现完整 E2B REST API 与 WebSocket 流式通道，E2B SDK 仅改 URL 即可接入
- 多后端路由：E2B Cloud 透传、agent-sandbox（K8s CRD）、OpenSandbox（容器）
- 内置认证、限流、审计日志与 OpenTelemetry 可观测性
- HTTPS 证书启动加载与定期热重载，证书状态导出为指标

## 适用场景

- 已有 E2B SDK 代码需迁移到自托管沙箱后端，避免厂商锁定
- 在 Kubernetes 上通过 agent-sandbox CRD 运行沙箱集群
- 多个沙箱集群间做动态路由、负载均衡与故障转移

## 场景标签

 · 领域:AI agent 基础设施/沙箱运行时

## 证据(README 行号)

> L25:  The E2B-compatible gateway for AI agent sandboxes — one API, any backend.
> L27: E2BGateway acts as an abstraction gateway layer for AI agent sandboxes. It provides a fully compatible interface al
> L66: E2BGateway implements the complete E2B REST API:

## 星数曲线

```mermaid
xychart-beta
    title "e2bgateway/e2bgateway 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-25", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ae016dead0cb` · [字段定义](../../DATASET.md)*
