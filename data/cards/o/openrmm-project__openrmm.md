# openrmm-project/openrmm

⭐ 24 · Go · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/openrmm-project/openrmm) · [官网](https://openrmm.io) · 组织维护 · 中文 README

**面向 IT/MSP 的自托管 RMM，内置人工审批的 AI 助手**

自托管的开源远程监控与管理（RMM）平台：自带跨平台 Go agent、可插拔远程访问（原生远程桌面/浏览器终端/MeshCentral/RustDesk）、脚本库、监控告警、策略继承、RBAC 与审计链。AI 部分：控制台内聊天通过 OpenAI 兼容 API 接任意模型（含本地模型），模型读取设备状态并以工具调用提出操作建议，每个变更操作需人工审批，支持 dry-run 预览与只增审计日志；另提供 MCP server 供外部 AI 接入，同样受权限过滤与审批约束。Docker Compose 自托管部署，AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 聊天带工具调用：模型读取设备状态并提议操作，人工审批后才执行
- BYO 模型：任意 OpenAI 兼容端点，支持本地模型
- MCP server 以 scoped token 或 OAuth 2.1 接入外部 AI（Claude/ChatGPT）
- 经典 RMM 能力：Client→Site→Agent 层级、RBAC、脚本库、监控检查与策略

## 适用场景

- MSP/IT 团队自托管管理客户设备资产与监控告警
- 用自然语言让 AI 助手批量执行设备操作并保留人工审批
- 在数据不出内网的前提下使用本地模型辅助运维

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An **open-source, self-hosted RMM** (Remote Monitoring & Management) with a
> L45: - **BYO AI model** — any OpenAI-compatible endpoint (OpenAI, Ollama, vLLM, …).
> L62: - **MCP server** — connect external AI (Claude, ChatGPT, …) to manage the fleet,

## 星数曲线

```mermaid
xychart-beta
    title "openrmm-project/openrmm 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 25
    line [11, 12, 13, 14, 15, 17, 16, 17, 18, 21, 22, 23, 24, 24]
```

2026-11-26 11 → 2026-12-25 24（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d49ea57ab0c0` · [字段定义](../../DATASET.md)*
