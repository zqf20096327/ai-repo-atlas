# initMAX/zabbix-mcp-server

⭐ 268 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**把 Zabbix API 全量暴露为 MCP 工具的服务器，供 AI 客户端调用**

initMAX 维护的 MCP 服务器，将 Zabbix API（5.0–8.0）的全部 68 个 API 组封装为 241 个工具，另加 15 个扩展工具（预关联视图、PNG 图表导出、z-score 异常检测、线性回归容量预测、PDF 报告、两步写确认等）。以独立 HTTP 服务运行，支持多 Zabbix 实例、多令牌鉴权（OAuth 2.1/bearer）、只读模式、速率限制、工具过滤以控制 LLM 上下文占用，以及 9090 端口的管理门户（含为 20 个 AI 客户端生成配置的向导）。Linux 上通过安装脚本部署 systemd 服务，另有无 root 的用户级安装与 Docker 部署。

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

- 覆盖 68 个 Zabbix API 组共 241 个工具，另含 15 个扩展工具
- 多服务器、多令牌鉴权与按 token/按服务器的只读写保护
- 工具过滤与紧凑输出模式以降低 LLM 上下文占用
- 管理门户含 Client MCP Wizard，为 20 个 AI 客户端生成配置片段

## 适用场景

- 让 AI 助手查询主机状态、确认事件、管理 Zabbix 模板
- 生产/测试多套 Zabbix 实例的统一 AI 接入网关
- 运维场景下用自然语言生成 PDF 监控报告
- 对写操作需二次确认与审计的场景接入 AI 工具

## 场景标签

 · 领域:IT 运维/监控工具集成

## 证据(README 行号)

> L24: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L26: The server runs as a standalone HTTP service. AI clients connect to it over the network.

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 255 --> 269
    line [256, 257, 259, 260, 261, 263, 264, 265, 266, 268, 268]
```

2026-11-27 256 → 2026-12-26 268（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5e5206f7c395` · [字段定义](../../DATASET.md)*
