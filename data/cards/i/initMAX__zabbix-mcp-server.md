# initMAX/zabbix-mcp-server

⭐ 260 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**把完整 Zabbix API 暴露为 MCP 工具的服务器**

由 initMAX 开发的 MCP 服务器，将 Zabbix API 的 68 个方法组（241 个工具）封装为 MCP 工具，供接入的 AI 客户端调用，实现查询主机、检查问题、管理模板、确认事件等 Zabbix 操作；另提供 14 个扩展工具（预关联视图、PNG 图表导出、异常检测、容量预测、PDF 报告等）。以独立 HTTP 服务运行，支持多 Zabbix 实例、命名 token 鉴权、只读模式、速率限制、管理 Web 门户，提供 systemd 与 Docker 部署脚本。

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

- 封装 68 个 Zabbix API 方法组共 241 个工具，另有 14 个扩展工具
- 多服务器与多 token 支持：命名 token 带作用域、IP 限制与有效期
- 端口 9090 管理门户含面向 14 个 AI 客户端的 MCP 配置生成向导
- 只读模式、两步写确认、每客户端 300 次/分钟速率限制

## 适用场景

- 让 AI 助手直接查询和操作 Zabbix 监控数据
- 运维团队通过对话界面管理主机、模板与告警
- 生成 PDF 报表与容量预测等运维扩展分析

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L29: - **Complete API coverage** - All 68 Zabbix API groups (241 tools): hosts, problems, triggers, templates, users, da
> L31: - **Admin web portal** - Full web UI on port 9090 for managing tokens, users, servers, templates, settings, and aud

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 243 --> 261
    line [244, 247, 248, 249, 250, 251, 252, 253, 254, 255, 256, 257, 259, 260, 260]
```

2026-11-07 244 → 2026-12-07 260（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `16891cbd6a16` · [字段定义](../../DATASET.md)*
