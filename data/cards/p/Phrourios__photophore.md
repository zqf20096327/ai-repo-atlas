# Phrourios/photophore

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Phrourios/photophore) · [官网](https://photophore.dev) · 组织维护

**自托管 AI 的安全监控：发现无鉴权服务并留存证据**

面向自托管 AI 环境的安全监控工具：扫描网络中的模型服务器、聊天界面与 MCP 服务器并标注是否要求登录，记录主机、端口、模型与 MCP 工具的变化，将模型加载匹配到调用它的进程/容器/地址，并提供诱饵模型服务器与案件（notes/evidence/timeline）管理。架构为签名事件的传感器加本地 SQLite hub，可经 Docker Compose、安装器或 Proxmox LXC 部署，hub 最低 2 核/1GB 内存/8GB 磁盘。提供只读 MCP 服务器供 AI 助手接入，官方声明尚未接受外部安全评审。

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

- 扫描模型服务器、聊天界面与 MCP 服务器并识别无鉴权服务
- 诱饵模型服务器：任何调用都值得关注
- 传感器签名事件单向发送，hub 用 SQLite 存储并生成 findings
- 带 SDK 可自写传感器，输出 SARIF 并对接 Timesketch 与告警渠道

## 适用场景

- 检查家用服务器上是否有无需登录即可调用的 Ollama 服务
- 持续监控自托管 AI 环境中模型与端口的变化
- 为可疑的诱饵服务调用收集证据并导出案件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Security monitoring for self-hosted AI.
> L87: - **Sensors** watch one thing each: the network, a host, a decoy, model use, Prometheus or Wazuh. Each one signs it
> L99: |**An AI assistant**|A read-only MCP server with profiles that limit how much it can see. Setup for the Pi agent is

## 星数曲线

```mermaid
xychart-beta
    title "Phrourios/photophore 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-24 8 → 2026-12-26 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `26ce0b086d7f` · [字段定义](../../DATASET.md)*
