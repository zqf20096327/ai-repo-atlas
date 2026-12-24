# google/agentmesh

⭐ 1,993 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/google/agentmesh) · [官网](https://google.github.io/agentmesh/) · 组织维护

**AI agent 私有网络节点：发布/发现服务并验证身份**

Google 开源的 AI agent 专用网络：节点运行在 agent 旁，提供工具与模型的发布、跨节点发现与调用、可验证身份三项能力；默认零可达、按服务名授权、凭据来自 OIDC/bootstrap 并短时离线可验证。节点可直接互联或经 relay 中转，覆盖笔记本、容器、集群与 NAT 后的设备。`agentmesh-node` 可独立作为本地多协议 LLM 网关，供 Antigravity、Claude Code、Codex CLI、Gemini CLI 等编码 agent 使用，带系统托盘切换器与用量统计。提供 Homebrew、deb/rpm/apk、Scoop 与安装脚本。pre-1.0 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零可达默认策略与基于服务名的授权（mesh policy）
- OIDC/bootstrap 注册并签发短时离线可验证凭据
- agentmesh-node 独立作为本地多协议 LLM 网关（含托盘切换与 token/cost 统计）
- MCP 工具、A2A agent 与推理模型的网络暴露

## 适用场景

- 为多个编码 agent 统一提供本地 LLM 网关与信任区切换
- 跨笔记本/容器/集群组建 agent 私有网络
- 在没有直连条件的节点间经 relay 中转服务调用

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Agent Mesh** is a private network for AI agents. A
> L114: |`agentmesh-node`|Runs next to your agent or service. Works standalone as a local-first multi-protocol LLM gateway

## 星数曲线

```mermaid
xychart-beta
    title "google/agentmesh 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1135 --> 2063
    line [1212, 1420, 1476, 1597, 1750, 1803, 1835, 1855, 1864, 1875, 1885, 1893, 1902, 1914, 1920, 1924, 1931, 1951, 1954, 1957, 1967, 1968, 1972, 1975, 1982, 1983, 1986]
```

2026-11-25 1,212 → 2026-12-24 1,986（+774）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `75fa470f996b` · [字段定义](../../DATASET.md)*
