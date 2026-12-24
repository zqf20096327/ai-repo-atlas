# initMAX/zabbix-mcp-server

⭐ 268 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**把 Zabbix API 暴露为 256 个 MCP 工具的服务器**

initMAX 维护的独立 HTTP 服务，通过 Model Context Protocol 将全部 Zabbix API（68 个 API 组、241 个工具）及 15 个扩展工具暴露给 AI 客户端，支持 Zabbix 5.0–8.0 与多实例连接。管理门户提供令牌、用户、服务器与审计管理，支持 OAuth 2.1/bearer 认证、只读模式、速率限制、PDF 报告、Prometheus 指标与 OpenTelemetry 导出。通过 install.sh 安装为 systemd 服务或用户模式运行，支持 Docker 部署，运行需 Linux 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 68 个 Zabbix API 组（241 工具）加 15 个扩展工具
- 管理门户（端口 9090）含面向 20 个 AI 客户端的 MCP 配置向导
- 多令牌认证、作用域、IP 限制与按客户端速率限制
- 工具过滤与紧凑输出模式以控制 LLM 上下文占用

## 适用场景

- 用 Claude/VS Code 等 AI 客户端查询主机、确认事件、管理模板
- 运维团队将 Zabbix 监控操作接入 AI 助手工作流
- 多套 Zabbix 环境（生产/预发）统一通过一个 MCP 服务器接入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L26: The server runs as a standalone HTTP service. AI clients connect to it over the network.

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 254 --> 267
    line [255, 256, 257, 259, 260, 261, 263, 264, 265, 266, 266]
```

2026-11-25 255 → 2026-12-24 266（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `814e2b33a467` · [字段定义](../../DATASET.md)*
