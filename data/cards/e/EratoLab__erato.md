# EratoLab/erato

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/EratoLab/erato) · [官网](https://erato.chat/) · 组织维护

**可自托管部署的开源 AI 平台，面向企业内部运行 LLM 应用**

Erato 是一个以 Rust 实现的开源 AI 平台，定位为自托管部署场景：提供 Helm chart 以便在 Kubernetes 上部署，支持多种 SSO 提供商用于组织内登录，架构上可通过 MCP 服务器扩展自定义集成。README 说明其资源占用较小，开发环境通过 git clone 仓库获取源码，采用 AGPL-3.0-only 许可证分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为自托管部署设计，附 Helm chart
- 支持多种 SSO 提供商
- 通过 MCP 服务器扩展自定义集成
- AGPL-3.0-only 开源许可

## 适用场景

- 在企业内网自托管一套 AI 聊天平台
- 用 Helm 在 Kubernetes 集群中部署 AI 服务
- 对接组织已有 SSO 登录体系

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: - 🚀 Built for self-hosted deployments (Helm charts included)
> L12: - 🔌 Extensible architecture for custom integrations via MCP servers

## 星数曲线

```mermaid
xychart-beta
    title "EratoLab/erato 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-22", "2026-12-24"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-25 19 → 2026-12-24 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2e38fee11cda` · [字段定义](../../DATASET.md)*
