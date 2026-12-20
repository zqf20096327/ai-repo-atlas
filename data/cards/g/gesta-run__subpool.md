# gesta-run/subpool

⭐ 119 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护 · 中文 README

**团队自托管 AI 订阅额度池，统一 key 分配与治理**

Subpool 是自托管控制面：管理员将授权的订阅与 API 账户组合成池，向员工分发专用 API key，在单一托管端点后聚合订阅与付费 API 容量，并监控账户健康、剩余额度与重置可用性。提供 OpenAI 兼容的 Responses 与 Chat Completions API，可独立限速、过期、吊销员工访问，按 key 记录 token 遥测。上游凭证加密存储，不持久化对话内容。以单个 Go 服务加内嵌 React 控制台与 PostgreSQL 实现，通过 Docker Compose 部署，需反向代理终结 TLS。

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

- 将订阅与 API 容量聚合到单一管理端点，优先订阅容量、可回退付费 API 账户
- 员工 key 可独立限速、过期与吊销，分配关系可审计
- 提供 OpenAI 兼容 Responses 与 Chat Completions API 及图像端点
- 按 key 与订阅原生单位记录输入/输出 token 遥测

## 适用场景

- 企业内多团队分配与治理 AI 订阅额度
- 在不存储对话内容的前提下统一管理员工模型访问
- 监控订阅账户健康与剩余容量并审计 key 分配

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.
> L35: Subpool is a single Go service with an embedded React console and PostgreSQL persistence.
> L39: Requires Docker Engine and Docker Compose.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 115 --> 120
    line [116, 117, 118, 119, 118, 119, 119]
```

2026-11-21 116 → 2026-12-20 119（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f0a18eee37c0` · [字段定义](../../DATASET.md)*
