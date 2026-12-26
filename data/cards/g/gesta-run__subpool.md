# gesta-run/subpool

⭐ 118 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护 · 中文 README

**团队自托管的 AI 订阅额度分配与治理控制面**

Subpool 是一个自托管的 Go 单服务（内嵌 React 控制台、PostgreSQL 持久化），管理员将授权的订阅账号与 API 账号组合成池，向员工分发专属 API key，监控账号健康与剩余额度，并通过 OpenAI 兼容的 Responses 与 Chat Completions API 统一暴露，不存储对话内容、加密上游凭据。支持订阅容量优先、付费 API 回退，按 key 限流/过期/吊销。Docker Compose 部署，无需本地构建镜像。Codex 可通过配置文件将请求路由至 Subpool。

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

- 将多个订阅与 API 账号聚合到一个受管端点，员工用同一 key 访问
- OpenAI 兼容 Responses/Chat Completions API，支持 default 模型占位替换
- 额度遥测按 API key 与订阅原生单位统计，支持额度查询端点
- 加密上游凭据，不持久化 prompt 与响应内容

## 适用场景

- 团队统一分配和管理成员的 AI 订阅额度
- 将 Codex 等客户端流量路由到共享账号池
- 审计员工 key 的 token 用量与账号健康状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.
> L35: Subpool is a single Go service with an embedded React console and PostgreSQL persistence.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 117 --> 120
    line [118, 119, 118, 119, 118, 118]
```

2026-11-27 118 → 2026-12-26 118（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fa0391849a8d` · [字段定义](../../DATASET.md)*
