# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**给 Claude/Cursor 等 MCP 工具接入 AutoMem 持久记忆的客户端**

MCP 客户端，连接各 AI 平台与 AutoMem 图+向量记忆后端，使对话间的决策、偏好与上下文可持久存储和检索。提供记忆的存储、召回（ID/标签/混合排序检索）、关联、更新与删除等工具，并带各平台的配置向导：Claude Desktop 的 .mcpb 扩展、Claude Code 插件、Cursor 规则与会话钩子等。默认通过引导安装器部署本地 Docker 版 AutoMem 服务，也可用 Railway 托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- store/recall/associate/update/delete 等记忆操作工具，混合检索含向量、关键词、标签与图扩展
- 11 种可编辑的记忆关系类型与多跳召回（expand_entities）
- 面向 Claude Desktop/Claude Code/Cursor/Copilot 等的分平台配置向导与钩子
- 批量写入（≤500 条）与按标签批量删除、分页枚举

## 适用场景

- 让编码助手跨会话记住项目决策与代码风格偏好
- 在多个 MCP 平台间共享同一份记忆
- 为本地或云端的 AutoMem 服务快速配置客户端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: AutoMem MCP connects your AI to persistent memory powered by **AutoMem** - a graph-vector memory service.
> L191: - MCP client that connects AI platforms to AutoMem
> L197: - Backend memory service with graph + vector storage

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-26 67 → 2026-12-25 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2372ea1510f3` · [字段定义](../../DATASET.md)*
