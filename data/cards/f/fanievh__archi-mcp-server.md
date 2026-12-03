# fanievh/archi-mcp-server

⭐ 45 · Java · MIT · 推送 2026-11-05 · [GitHub](https://github.com/fanievh/archi-mcp-server) · 个人维护

**将 Archi 的 ArchiMate 模型经 MCP 暴露给 LLM 客户端的插件**

以 Eclipse PDE 插件形式运行在 Archi 建模工具内，内嵌 HTTP 服务器（MCP 协议，默认 127.0.0.1:18090），使任何 MCP 兼容 LLM 客户端可对当前打开的 ArchiMate 模型进行自然语言查询、检索、关系遍历、视图构图与内容修改。提供 74 个 MCP 工具与 14 个参考资源；带人工审批门（Approval Mode）、只读模式、TLS 加密与 bearer token 认证；支持通过 Eclipse pluginCustomization 批量预置配置，并提供 Xvfb 下容器/headless 部署文档。要求 Archi 5.8+ 与 Java 21+。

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

- 74 个 MCP 工具与 14 个 ArchiMate 参考资源
- 审批模式：模型修改需人工确认后生效
- 只读模式仅暴露 20 个读取类工具
- 支持 TLS、bearer token 认证与批量预置配置

## 适用场景

- 用自然语言查询企业架构模型中的应用、服务与依赖关系
- 让 LLM 辅助生成并自动布局 ArchiMate 视图
- 在审批模式下让 AI 代理安全地修改架构模型

## 场景标签

 · 领域:企业架构建模/LLM工具接入

## 证据(README 行号)

> L3: An Eclipse PDE plugin for Archi that exposes ArchiMate models through the Model Context Protocol (MCP), enabling LLM
> L7: Archi MCP Server embeds an HTTP server inside Archi that speaks MCP. Once running, any MCP-compatible LLM client (Cl
> L9: The server provides **74 MCP tools** across querying, searching, creating, layout, routing, assessment, batch operat

## 星数曲线

```mermaid
xychart-beta
    title "fanievh/archi-mcp-server 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 35 --> 46
    line [39, 40, 36, 40, 41, 42, 44, 45, 45]
```

2026-10-31 39 → 2026-12-03 45（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0aaee14c6be7` · [字段定义](../../DATASET.md)*
