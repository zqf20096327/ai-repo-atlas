# thunderbird/thunderbolt

⭐ 4,841 · TypeScript · MPL-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/thunderbird/thunderbolt) · [官网](https://thunderbolt.io) · 组织维护

**可本地部署的开源跨平台 AI 客户端，自选模型自有数据**

Thunderbolt 是一个开源、跨平台、可本地部署（on-prem）的 AI 客户端，覆盖 web、iOS、Android、Mac、Linux 和 Windows。支持前沿模型、本地模型与私有化部署模型接入。核心机制包括：Projects 工作区指令继承、/slug 调用的 Skills、模型嵌入的 Widgets 与沙箱 iframe 渲染的 HTML Artifacts、MCP 服务器连接、ACP 外部编码 Agent 接入、本地优先 SQLite 存储配合可选同步与端到端加密。附带单二进制终端编码 Agent（thunderbolt CLI）。提供 Docker Compose、Kubernetes、Pulumi (AWS) 三种自托管方式；社区代码采用 MPL 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台部署：web/iOS/Android/Mac/Linux/Windows，支持 on-prem 自托管
- 兼容前沿模型、本地模型与私有化模型，支持 MCP 服务器与 ACP 编码 Agent 接入
- 本地优先 SQLite 存储，可选多设备同步与端到端加密
- 提供 Docker Compose / Kubernetes / Pulumi (AWS) 三种自托管目标

## 适用场景

- 企业在内网环境自托管 AI 客户端，数据不出本地
- 需要在不同设备间端到端加密同步对话记录
- 通过 MCP 与外部编码 Agent 扩展客户端能力

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Thunderbolt is an open-source, cross-platform AI client that can be deployed on-prem anywhere.
> L10: - 🧠 Compatible with frontier, local, and on-prem models.
> L41: - CLI — `thunderbolt`, the single-binary terminal coding agent, and the ACP/MCP bridge that connects it to the app

## 星数曲线

```mermaid
xychart-beta
    title "thunderbird/thunderbolt 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4821 --> 4841
    line [4822, 4824, 4827, 4826, 4827, 4828, 4830, 4828, 4826, 4827, 4829, 4830, 4832, 4834, 4835, 4836, 4837, 4838, 4839, 4840, 4840]
```

2026-11-08 4,822 → 2026-12-08 4,840（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `08a4b5c6d14d` · [字段定义](../../DATASET.md)*
