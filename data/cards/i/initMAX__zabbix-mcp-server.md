# initMAX/zabbix-mcp-server

⭐ 259 · Python · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**给 AI 客户端接入 Zabbix 完整 API 的 MCP 服务器**

由 initMAX 开发维护的 MCP 服务器，把整个 Zabbix API 以工具形式暴露给 ChatGPT、Claude、VS Code、Codex、JetBrains 等兼容 MCP 的 AI 客户端，覆盖 68 个 Zabbix API 组（241 个工具）及 14 个扩展工具（聚合查询、PDF 报告、异常检测、容量预测、两步写确认等）。以独立 HTTP 服务运行，提供管理 Web 门户（令牌/用户/多服务器/审计日志）、多令牌鉴权、只读模式、速率限制、systemd 部署与 Docker 支持。需 Linux 服务器、Python 3.10+ 与 Zabbix API token。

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

- 覆盖 68 个 Zabbix API 组共 241 个工具，含 14 个扩展工具
- 管理门户含 Client MCP Wizard，可生成 14 种 AI 客户端的配置片段
- 多服务器、多令牌鉴权（作用域、IP 限制、过期时间）与每令牌只读模式
- systemd 服务、logrotate、Docker 支持与免重启配置加载

## 适用场景

- 让 AI 助手查询主机状态、问题事件并确认告警
- 通过对话管理 Zabbix 模板、主机与触发器
- 对多套生产/预发 Zabbix 实例做统一 AI 辅助运维
- 生成监控状态 PDF 报告与容量预测

## 场景标签

 · 领域:IT 运维/监控基础设施

## 证据(README 行号)

> L23: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L25: The server runs as a standalone HTTP service. AI clients connect to it over the network.
> L29: - **Complete API coverage** - All 68 Zabbix API groups (241 tools): hosts, problems, triggers, templates, users, da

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b0ce88da9078` · [字段定义](../../DATASET.md)*
