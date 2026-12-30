# Jcorderop02/packet-tracer-mcp

⭐ 18 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Jcorderop02/packet-tracer-mcp) · 个人维护

**让 LLM 客户端通过 MCP 控制 Cisco Packet Tracer 9 的服务器**

用 TypeScript 编写、运行于 Bun 的 MCP 服务器，通过挂在 Packet Tracer 编辑器上的 .pts 扩展与本地 HTTP bridge，调用 PT 9 的原生 IPC API，从外部创建拓扑、配置路由器、运行模拟。提供 84 个 MCP 工具，覆盖设备/链路编辑、canvas 快照、.pkt 保存读取、CLI 执行、BGP/OSPF/VLAN/IPv6/VoIP/无线等配方与诊断。要求 PT 9.0 与 Bun>=1.2，项目自述为实验性，集成在 macOS 9.0.1.0858 上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 84 个 MCP 工具，分组覆盖桥接诊断、canvas 编辑、快照与模拟操作
- 通过自有 .pts 扩展与本地 HTTP bridge 调用 PT 9 原生 IPC API
- 支持 streamable-HTTP（:39001）与 stdio 两种 MCP 接入方式
- 内置拓扑配方（chain/star 等）与 dry-run 预估、canvas 修复工具

## 适用场景

- 用自然语言让 MCP 客户端搭建并验证 CCNA/CCNP 练习拓扑
- 批量生成 IOS CLI 配置用于教学文档或在真实硬件复现实验
- 对 .pkt 工程做快照对比、修复与版本化存档

## 场景标签

 · 领域:网络工具/AI 基础设施

## 证据(README 行号)

> L18: Servidor Model Context Protocol para controlar **Cisco Packet Tracer 9.0**
> L14: MCP tools
> L265: `packet-tracer-mcp` expone **84 herramientas MCP** agrupadas por dominio.

## 星数曲线

```mermaid
xychart-beta
    title "Jcorderop02/packet-tracer-mcp 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-23", "2026-12-30"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-01 17 → 2026-12-30 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `22afc979ff96` · [字段定义](../../DATASET.md)*
