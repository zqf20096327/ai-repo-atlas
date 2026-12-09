# Giordyfish/evokai

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Giordyfish/evokai) · [官网](https://giordyfish.github.io/evokai/) · 个人维护

**给产品内置受治理 AI 助手的开源后端服务**

以单一开源服务形式提供，将 agent 后端、聊天与语音界面、管理控制台、治理与监控打包，供公司把 AI 助手接入自己的产品：应用通过 server key 接入，其用户以登录身份操作应用数据与动作。关键机制包括基于 MCP 以用户凭据调用应用工具、每应用授权与预算硬上限、数据驻留与保留策略、OWASP LLM Top 10 映射的安全层、发布前 evals 与从实际配置生成的 AI Act/GDPR 合规文档。状态为实验性，0.x 版本接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 以登录用户自身凭据调用应用工具，并按用户过滤权限
- 每应用授权与月/日预算硬上限，模型调用前强制执行
- AI Act/GDPR/ISO 27001 映射合规文档由实际配置生成并带快照与差异
- 提供 Web Components 聊天/语音界面与 TypeScript/Python 无头客户端

## 适用场景

- 给自己的 Web 应用加上能操作其数据的 AI 助手
- 在 Slack、Teams、邮件等渠道提供员工助手
- 满足安全审查要求的 AI 功能上线流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: The agent backend, the chat and voice interface, the admin console, the governance and the monitoring, in one
> L38: |⚙️ **The agent backend**|The runtime and the API: model calls with fallbacks, your app's tools over MCP, confirmat

## 星数曲线

```mermaid
xychart-beta
    title "Giordyfish/evokai 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `72fefcf77c20` · [字段定义](../../DATASET.md)*
