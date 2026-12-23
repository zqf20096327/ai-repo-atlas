# thunderbird/thunderbolt

⭐ 4,842 · TypeScript · MPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/thunderbird/thunderbolt) · [官网](https://thunderbolt.io) · 组织维护

**可本地/私有化部署的开源跨平台 AI 客户端**

Thunderbolt 是一个开源、跨平台、可私有化部署的 AI 客户端，覆盖 web、iOS、Android、Mac、Linux 与 Windows，兼容云端前沿模型、本地模型与 on-prem 模型。功能包括 Projects 工作区、Skills 指令包、模型内嵌 Widget、沙箱 HTML Artifacts、语音模式、MCP 服务器连接、ACP 外部编码代理接入、SQLite 本地优先存储与可选端到端加密同步。本地开发用 make 系列命令启动，自托管提供 Docker Compose、Kubernetes、Pulumi(AWS) 三种部署目标。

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

- 全平台客户端（web/iOS/Android/Mac/Linux/Windows），支持私有化部署
- 兼容前沿模型、本地模型与 on-prem 模型
- 支持 MCP 服务器与 ACP 外部编码代理接入
- 本地优先 SQLite 存储，可选多设备同步与端到端加密

## 适用场景

- 企业内部私有化部署 AI 对话客户端
- 将本地或自托管模型接入统一客户端使用
- 通过 MCP 服务器扩展模型可调用的工具

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Thunderbolt is an open-source, cross-platform AI client that can be deployed on-prem anywhere.
> L10: - 🧠 Compatible with frontier, local, and on-prem models.
> L41: - CLI — `thunderbolt`, the single-binary terminal coding agent, and the ACP/MCP bridge that connects it to the app

## 星数曲线

```mermaid
xychart-beta
    title "thunderbird/thunderbolt 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4826 --> 4843
    line [4827, 4829, 4830, 4832, 4834, 4835, 4836, 4837, 4838, 4839, 4840, 4841, 4839, 4837, 4838, 4837, 4839, 4840, 4841, 4842]
```

2026-11-24 4,827 → 2026-12-23 4,842（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0723735d1dfb` · [字段定义](../../DATASET.md)*
