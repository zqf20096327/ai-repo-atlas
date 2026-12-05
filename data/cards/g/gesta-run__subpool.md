# gesta-run/subpool

⭐ 118 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护 · 中文 README

**团队自托管的 AI 订阅额度分配与治理网关**

以单个 Go 服务实现的订阅容量控制平面，内嵌 React 管理控制台，使用 PostgreSQL 持久化。管理员将订阅账号与 API 账号组合为池，向员工发放专属密钥，监控账户健康与剩余额度，并通过 OpenAI 兼容的 Responses 与 Chat Completions API 统一暴露。上游凭据加密存储，不保存对话内容。部署要求 Docker Engine 与 Docker Compose，从 ECR Public 拉取镜像，无需本地构建。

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

- 将多个订阅与 API 账号聚合成单一受管端点
- OpenAI 兼容 Responses / Chat Completions API 与按密钥限流、过期、吊销
- 追踪每密钥 token 遥测与提供商原生额度的剩余量
- 加密上游凭据且不持久化 prompt 与响应

## 适用场景

- 团队内部统一分配 AI 订阅额度给成员
- 订阅容量优先、付费 API 账号兜底的调度管理
- 审计成员密钥与上游账号的分配关系

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-11", "2026-11-13", "2026-11-22", "2026-11-25", "2026-12-05"]
    y-axis "stars" 114 --> 119
    line [115, 116, 115, 116, 117, 118, 118]
```

2026-11-02 115 → 2026-12-05 118（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `26758b572f01` · [字段定义](../../DATASET.md)*
