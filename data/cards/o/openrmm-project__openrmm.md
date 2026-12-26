# openrmm-project/openrmm

⭐ 24 · Go · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/openrmm-project/openrmm) · [官网](https://openrmm.io) · 组织维护

**给 MSP/IT 管理员的开源自托管 RMM，内置 AI 助手**

一个开源、可自托管的远程监控与管理（RMM）平台：自带 Go 编写的跨平台 agent（Windows/Linux/macOS，可自更新）、Client→Site→Agent 层级、RBAC、脚本库、补丁管理、监控告警与可插拔远程访问（native/terminal/meshcentral/rustdesk）。AI 部分通过任意 OpenAI 兼容端点（BYO 模型）以 tool-calling 读取设备状态并提议操作，默认需人工批准才执行变更，配干跑预览与只追加审计日志；另提供 MCP 服务器接入外部 AI，令牌/OAuth 2.1/IP 白名单加固。Docker Compose 或源码部署，需 PostgreSQL，控制台支持九种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自带 Go 单二进制跨平台 agent，支持服务端推送自更新
- AI 助手经 OpenAI 兼容端点（含 Ollama、vLLM 等本地端点）tool-calling 提议操作，默认人工批准
- MCP 服务器让 Claude/ChatGPT 等外部 AI 在同一权限过滤与审批护栏下管理设备
- 经典 RMM 能力：补丁管理、监控告警、策略继承、RBAC+TOTP+OIDC SSO、只追加审计链

## 适用场景

- 自托管替代闭源 SaaS RMM，让设备数据留在自己基础设施上
- 用自然语言让 AI 提议批量安装软件、生成离线设备报告，人工批准后执行
- 为 IT 团队提供远程桌面/终端访问、补丁审批与维护窗口管理
- 通过 MCP 把企业已有的外部 AI 接入设备管理流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: An **open-source, self-hosted RMM** (Remote Monitoring & Management) with a
> L41: - **Own Go agent** — single cross-platform binary (Windows/Linux/macOS), no runtime;
> L58: - **BYO AI model** — any OpenAI-compatible endpoint (OpenAI, Ollama, vLLM, …).

## 星数曲线

```mermaid
xychart-beta
    title "openrmm-project/openrmm 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 11 --> 25
    line [12, 13, 14, 15, 17, 16, 17, 18, 21, 22, 23, 24, 24]
```

2026-11-27 12 → 2026-12-26 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `17372ea74d37` · [字段定义](../../DATASET.md)*
