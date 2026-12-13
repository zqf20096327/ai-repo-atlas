# initMAX/zabbix-mcp-server

⭐ 261 · Python · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**让 AI 客户端通过 MCP 调用完整 Zabbix API 的服务端**

由 initMAX 维护的 MCP 服务器，将 Zabbix API 封装为 256 个工具（241 个 API 覆盖工具 + 15 个扩展工具），供 ChatGPT、Claude、VS Code、Codex、JetBrains 等 MCP 客户端通过网络调用，覆盖主机查询、问题确认、模板管理等操作。支持 Zabbix 5.0–8.0 多实例、OAuth 2.1 与 Bearer 多令牌认证、9090 端口管理门户、只读模式、工具过滤与限流；提供 systemd 安装脚本、用户态安装和 Docker 部署。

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

- 将全部 68 个 Zabbix API 组（241 工具）暴露为 MCP 工具，另有 15 个扩展工具
- 多令牌认证、IP 限制、只读模式与按客户端限流（300/min 默认）
- 管理门户含 Client MCP Wizard，可为 20 个 AI 客户端生成配置片段
- 扩展工具含异常检测、容量预测、PDF 报告与两步写审批

## 适用场景

- 让 AI 助手查询主机状态与活跃问题并确认告警
- 运维团队以受控方式向 AI 客户端开放 Zabbix 操作
- 通过扩展工具生成基础设施概览与 PDF 运维报告

## 场景标签

 · 领域:运维监控/AI 工具接入

## 证据(README 行号)

> L23: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L25: The server runs as a standalone HTTP service. AI clients connect to it over the network.

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13"]
    y-axis "stars" 250 --> 262
    line [251, 252, 253, 254, 255, 256, 257, 259, 260, 261, 261]
```

2026-11-14 251 → 2026-12-13 261（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `c9583e2f59e2` · [字段定义](../../DATASET.md)*
