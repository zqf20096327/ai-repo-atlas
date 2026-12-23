# ry-ops/unifi-mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ry-ops/unifi-mcp-server) · [官网](https://ry-ops.github.io/unifi-mcp-server/) · 个人维护

**给 AI 客户端暴露 UniFi 全套 API 工具的 MCP 服务器**

基于 FastMCP 的 MCP 服务器，把 UniFi Network、Site Manager、Protect、InnerSpace、Mobility 的 API 封装为 101 个工具，工具由 UniFi 官方 OpenAPI 规格生成并每周检查新版本。默认通过 api.ui.com 单一 API key 经云连接器访问控制台，也支持 LAN 直连本地模式。默认只读，写入需显式开启；危险操作有确认机制，Wi-Fi 密码不传给 AI。提供 uvx 运行、Claude Code 插件、容器镜像、Kubernetes 清单与 HTTP 远程模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 101 个工具：79 个 Network API 调用、10 个 Site Manager 工具、12 个助手工具
- 工具从 UniFi 官方 OpenAPI 规格生成，每周作业检查新 API 版本
- 默认只读注册，工具按只读/写入/破坏性分级，危险操作需确认
- UNIFI_DEMO=true 提供内置演示网络，无需 UniFi 账号

## 适用场景

- 用自然语言让 Claude 查询和管理 UniFi 网络设备与客户端
- 运行网络的安全审计与月度巡检
- 排查客户端联网、网线降速、PoE 供电等物理层问题
- 批量生成访客 Wi-Fi 凭证或调整防火墙规则

## 场景标签

 · 领域:网络管理/MCP 工具

## 证据(README 行号)

> L13:  Ask your UniFi network anything. An MCP server that gives Claude, or any MCP client, the whole UniFi Network API, 
> L42: - 🛡️ **Read-only until you say otherwise.** Out of the box, only the tools that read are registered. Every tool is 
> L44: - 🐳 **Runs where you want it.** `uvx unifi-cloud-mcp`, the Claude Code plugin, a container image for amd64 and arm6

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/unifi-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-30 15 → 2026-12-23 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fc848bc8e6ce` · [字段定义](../../DATASET.md)*
