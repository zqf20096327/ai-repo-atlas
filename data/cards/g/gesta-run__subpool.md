# gesta-run/subpool

⭐ 118 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/gesta-run/subpool) · 组织维护

**团队自托管的 AI 订阅额度池化与治理控制面**

Subpool 是一个自托管控制平面：管理员将订阅账号与 API 账号组合成池，向员工分发专属 API key，监控账号健康与剩余额度，并以统一的 OpenAI 兼容接口（Responses/Chat Completions/图像端点）对外提供，不持久化对话内容，上游凭证加密存储。技术栈为 Go 单服务 + 内嵌 React 控制台 + PostgreSQL，通过 Docker Compose 部署。支持 Codex、GitHub Copilot、Google Antigravity 或 OpenAI 兼容账号接入，包含计费额度估算与 Copilot 场景下的 V2 远程压缩适配。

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

- 将订阅与 API 容量池化为单一受管端点，员工 key 独立限流/过期/吊销
- 暴露 OpenAI 兼容的 Responses 与 Chat Completions API
- 订阅额度优先、付费 API 账号回退的同 key 路由
- 加密上游凭证，不存储 prompt/响应内容

## 适用场景

- 团队内集中分配和审计各成员的 AI 订阅额度
- 用统一的员工 key 在 Codex 等客户端路由多个上游账号
- 监控上游账号健康与剩余订阅容量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Subpool is a self-hosted control plane for allocating, governing, and auditing AI subscription capacity across team
> L25: - Expose OpenAI-compatible Responses and Chat Completions APIs.

## 星数曲线

```mermaid
xychart-beta
    title "gesta-run/subpool 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-22", "2026-11-25", "2026-12-09"]
    y-axis "stars" 114 --> 119
    line [116, 115, 116, 117, 118, 118]
```

2026-11-10 116 → 2026-12-09 118（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eb3cb0fcce56` · [字段定义](../../DATASET.md)*
