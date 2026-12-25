# ry-ops/unifi-mcp-server

⭐ 19 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ry-ops/unifi-mcp-server) · [官网](https://ry-ops.github.io/unifi-mcp-server/) · 个人维护

**把 UniFi 网络全量 API 暴露给 AI 客户端的 MCP 服务器**

基于 MCP 协议的 UniFi 网络管理服务器，默认注册 101 个工具，覆盖 Network API 全部 79 个调用及 10 个 Site Manager 工具，可选启用 Protect、InnerSpace 与 Mobility 工具；工具由 developer.ui.com 官方 OpenAPI 规范生成，每周检查新版本并提示重新生成。默认经 api.ui.com 云端以单个 API key 访问，也可配置直连局域网控制台；出厂只读，需显式开启写操作，并带确认码等风险拦截。提供 uvx、Claude Code 插件、容器镜像、Kubernetes 清单与演示模式。面向使用 UniFi 设备并通过自然语言管理网络的用户。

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

- 101 个工具覆盖 Network、Site Manager 等 5 类 UniFi API，工具由官方 OpenAPI 规范生成并每周比对更新
- 默认只读，工具按只读/写入/破坏性分级，Wi-Fi 密码不发给 AI，危险操作需确认
- 11 个 prompt playbook 串联工具排障、安全审计与访客网络管理
- UNIFI_DEMO=true 提供无需 UniFi 账号的演示网络

## 适用场景

- 用自然语言查询和操作家庭或办公室的 UniFi 网络
- 对网络做安全审计并生成整改计划
- 排查客户端卡顿、离线设备、网线降速等物理层问题
- 不买 UniFi 设备先在演示网络试用

## 场景标签

 · 领域:网络管理/AI 工具集成

## 证据(README 行号)

> L16:  Ask your UniFi network anything. An MCP server that gives Claude, or any MCP client, the whole UniFi Network API, 
> L33: - 🧬 **Generated from UniFi's official specs.** Each API tool is built from the OpenAPI specs UniFi publishes on dev
> L46: - 🛡️ **Read-only until you say otherwise.** Out of the box, only the tools that read are registered. Every tool is 

## 星数曲线

```mermaid
xychart-beta
    title "ry-ops/unifi-mcp-server 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-30 15 → 2026-12-25 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a636dd26f349` · [字段定义](../../DATASET.md)*
