# initMAX/zabbix-mcp-server

⭐ 265 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**给运维团队用的 Zabbix API 全量 MCP 服务器**

以独立 HTTP 服务运行的开源 MCP 服务器，将整个 Zabbix API 暴露为 256 个工具，支持 Zabbix 5.0–8.0 与多实例连接，供 Claude、ChatGPT、VS Code 等 MCP 客户端调用，可查询主机、确认事件、管理模板等。机制上提供命名令牌与作用域的多令牌认证、OAuth 2.1/bearer、按客户端限流、只读模式、两步写确认、工具过滤以控制上下文规模，附 9090 端口管理门户、使用统计与 PDF 报告。安装依赖 Linux + Python 3.10+，经安装脚本部署 systemd 服务，另有 Docker 部署文档。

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

- 覆盖全部 68 个 Zabbix API 组（241 工具）加 15 个扩展工具（异常检测、容量预测、PDF 报告等）
- 多服务器与多令牌认证，含 IP 限制、过期与作用域管理
- 只读模式、两步写审批（action_prepare/confirm）与限流防护
- 管理门户含为 20 个 AI 客户端生成配置的 Client MCP Wizard

## 适用场景

- 让 AI 助手直接查询和操作 Zabbix 监控数据（主机、问题、触发器）
- 通过只读令牌给团队安全的监控问答入口
- 用扩展工具做容量预测、异常检测与 PDF 巡检报告
- 统一管理多个 Zabbix 环境的 AI 接入与审计

## 场景标签

 · 领域:IT 运维/监控

## 证据(README 行号)

> L24: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L26: The server runs as a standalone HTTP service. AI clients connect to it over the network.
> L32: - **Admin web portal** - Full web UI on port 9090 for managing tokens, users, servers, templates, settings, and aud

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 254 --> 266
    line [255, 256, 257, 259, 260, 261, 263, 264, 265, 265]
```

2026-11-22 255 → 2026-12-21 265（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `e3e13c8926ad` · [字段定义](../../DATASET.md)*
