# initMAX/zabbix-mcp-server

⭐ 269 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/initMAX/zabbix-mcp-server) · [官网](https://www.initmax.com) · 组织维护

**将完整 Zabbix API 暴露为 MCP 工具的服务器，供 AI 客户端调用**

由 initMAX 开发的 MCP 服务器，把 Zabbix API 封装为 256 个工具（241 个 API 覆盖工具 + 15 个扩展工具），支持 Zabbix 5.0–8.0 与多实例连接。以独立 HTTP 服务运行，MCP 客户端经网络接入；提供管理门户（端口 9090）、多令牌认证（OAuth 2.1/Bearer）、工具过滤、只读模式、限流、PDF 报告等运维机制。通过 install.sh 脚本部署为 systemd 服务，或以 Docker 部署。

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

- 覆盖全部 68 个 Zabbix API 组（241 工具）及 15 个扩展工具（预关联视图、异常检测、容量预测、PDF 报告等）
- 管理门户提供令牌、用户、服务器管理与面向 20 个 AI 客户端的配置生成向导
- 多令牌认证、按服务器/令牌的只读保护、每客户端限流（默认 300 次/分钟）
- 支持 systemd 部署、Docker、用户级免 root 安装与在线配置热更新

## 适用场景

- 在 Claude、Codex、VS Code 等 MCP 客户端中用自然语言查询主机状态、确认事件
- 运维团队为多个 Zabbix 实例提供统一的 AI 接入层并按令牌管控权限
- 通过扩展工具生成基础设施汇总与容量预测报告

## 场景标签

 · 领域:监控运维/MCP 基础设施

## 证据(README 行号)

> L24: **MCP** (Model Context Protocol) is an open standard that lets AI assistants (ChatGPT, Claude, VS Code Copilot, Jet
> L26: The server runs as a standalone HTTP service. AI clients connect to it over the network.

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-mcp-server 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 255 --> 270
    line [256, 257, 259, 260, 261, 263, 264, 265, 266, 268, 269, 269]
```

2026-12-02 256 → 2026-12-31 269（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `005bc46feb14` · [字段定义](../../DATASET.md)*
