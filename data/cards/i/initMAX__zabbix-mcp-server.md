# initMAX/zabbix-mcp-server

⭐ 259 · Python · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**把完整 Zabbix API 暴露为 MCP 工具的服务器，供 AI 客户端操作监控**

由 initMAX 维护的 MCP 服务器，以独立 HTTP 服务运行，将 Zabbix API 全部 68 个方法组（241 个工具）封装为 MCP 工具，任何兼容 MCP 的 AI 客户端可查询主机、查看问题、管理模板、确认事件等。提供 14 个扩展工具（关联视图、异常检测、容量预测、PDF 报告、两步写确认等）、管理门户、多令牌认证、多 Zabbix 实例连接、只读模式、速率限制与自动重连。面向需要用 AI 助手操作 Zabbix 的运维/DevOps 人员，要求 Linux + Python 3.10+ 与 Zabbix API token。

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

- 完整覆盖 68 个 Zabbix API 组（241 个工具）并提供 14 个扩展工具
- 多令牌认证、作用域与 IP 限制、按服务器/令牌的只读写保护
- 管理 Web 门户含 Client MCP Wizard，可生成 14 种 AI 客户端的配置片段
- systemd 服务、logrotate、Docker 部署支持与每客户端 300 次/分钟速率限制

## 适用场景

- 让 Claude/ChatGPT 等 AI 客户端查询和确认 Zabbix 监控问题
- 用自然语言批量管理主机、模板与触发器
- 通过 AI 生成基础设施状态汇总与 PDF 报告

## 场景标签

 · 领域:IT 运维/监控基础设施

## 证据(README 行号)

> L23: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L25: The server runs as a standalone HTTP service. AI clients connect to it over the network.

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 243 --> 260
    line [246, 244, 247, 248, 249, 250, 251, 252, 253, 254, 255, 256, 257, 259, 259]
```

2026-11-02 246 → 2026-12-05 259（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3d6db7b621d0` · [字段定义](../../DATASET.md)*
