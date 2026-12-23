# gesta-run/subpool

⭐ 119 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护 · 中文 README

**给团队自托管的 AI 订阅额度池化与治理控制面**

单个 Go 服务（内嵌 React 控制台、PostgreSQL 持久化）构成的自托管控制面：管理员将授权的订阅账号与 API 账号组合成池，向员工分发专属 API key，监控账号健康与剩余额度，并对外暴露统一的 OpenAI 兼容 Responses/Chat Completions API。支持订阅额度优先、按 key 独立限速/过期/吊销、上游凭据加密，且不存储对话内容。部署需 Docker Engine 与 Docker Compose，从公开镜像拉取，无需本地构建。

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

- 池化订阅与 API 容量，统一 OpenAI 兼容端点
- 按 API key 独立限速、过期与吊销
- 订阅额度优先、付费 API 账号自动回退
- 端到端 token 遥测与密钥加密，不落盘对话内容

## 适用场景

- 团队共享多个 AI 订阅账号并按员工分配额度
- 用一个统一端点接入 Codex、GitHub Copilot 等客户端
- 审计各 key 的用量与账号池健康状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119, 118, 119, 119]
```

2026-11-24 117 → 2026-12-23 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c895164477ad` · [字段定义](../../DATASET.md)*
