# gesta-run/subpool

⭐ 118 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护

**团队自托管的 AI 订阅额度池化与治理控制面**

单个 Go 服务（内嵌 React 控制台、PostgreSQL 持久化），管理员将授权的订阅账号与 API 账号组合成池，向员工分发专属 API key，监控账号健康与剩余额度，并将容量经由统一的 OpenAI 兼容 Responses/Chat Completions 端点暴露。支持限流、过期、独立吊销员工访问，上游凭据加密存储，不持久化对话内容。通过 Docker Compose 部署发布镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 池化订阅与 API 容量到单一托管端点，员工 key 可限流/过期/吊销
- 暴露 OpenAI 兼容 Responses 与 Chat Completions API，含 WebSocket 路径
- 订阅额度监控支持 OpenAI Costs API 估算与 Bailian Token Plan 配额接入
- 上游凭据加密，不存储提示词/响应内容

## 适用场景

- 团队内统一分配和审计 AI 订阅额度
- 给员工发放受管控的 API key 并监控用量
- 让 Codex/Copilot 等客户端经统一端点路由请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-31"]
    y-axis "stars" 117 --> 120
    line [118, 119, 118, 119, 118, 118]
```

2026-12-02 118 → 2026-12-31 118（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f63035bb7746` · [字段定义](../../DATASET.md)*
