# fanievh/archi-mcp-server

⭐ 50 · Java · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fanievh/archi-mcp-server) · 个人维护

**通过 MCP 让 LLM 查询与修改 Archi 企业架构建模工具的 ArchiMate 模型**

Eclipse PDE 插件，在 Archi 内嵌入一个 MCP HTTP 服务器，使 Claude、Cline、LM Studio 等 MCP 客户端能以自然语言查询、搜索、遍历、创建和修改当前打开的 ArchiMate 模型。提供 76 个 MCP 工具（查询、布局、路由、评估、批量操作等）与 63 个资源（ArchiMate 参考资料、工作流指南）。带人工审批门、只读模式、TLS 与 bearer 认证等安全配置。面向使用 Archi 做企业架构建模并希望接入 LLM 的架构师，需要 Archi 5.8+ 与 Java 21+。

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

- 76 个 MCP 工具覆盖查询、创建、布局、路由、评估与批量操作
- 63 个 MCP 资源：ArchiMate 参考资料、工作流指南与 viewpoint 配方库
- 人工审批门与只读模式控制模型修改
- 支持 TLS 加密与 bearer-token 认证，支持多机器批量预置配置

## 适用场景

- 让 LLM 回答关于企业架构模型的自然语言问题
- 通过对话创建视图图并自动布局与路由连线
- 以只读模式部署供团队查询模型而不允许修改

## 场景标签

 · 领域:企业架构/建模工具集成

## 证据(README 行号)

> L3: An Eclipse PDE plugin for Archi that exposes ArchiMate models through the Model Context Protocol (MCP), enabling LLM
> L7: Archi MCP Server embeds an HTTP server inside Archi that speaks MCP. Once running, any MCP-compatible LLM client (Cl

## 星数曲线

```mermaid
xychart-beta
    title "fanievh/archi-mcp-server 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-30", "2027-01-01"]
    y-axis "stars" 44 --> 51
    line [45, 46, 47, 48, 50, 50]
```

2026-12-03 45 → 2027-01-01 50（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f84fd39f2818` · [字段定义](../../DATASET.md)*
