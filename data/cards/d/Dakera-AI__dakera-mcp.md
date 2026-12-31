# Dakera-AI/dakera-mcp

⭐ 10 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Dakera-AI/dakera-mcp) · [官网](https://dakera.ai) · 组织维护

**自托管 MCP 服务器：为 AI agent 提供持久化可查询记忆**

MCP server 形式的记忆引擎，将任何 MCP 兼容 agent 的对话记忆持久化并可查询。采用混合工具暴露机制：默认加载 14 个核心工具（存储、语义召回、混合检索、知识图谱、实体抽取等），其余工具通过发现/加载两个元工具按需获取，以控制 token 开销；支持 core/admin/power/all 四档 profile（14–106 个工具）。支持多语言标注、附件转录与图像索引（需服务端开启）、文档导入分块及引用。依赖 Dakera 服务端 v0.11.108–v0.12.3，不同版本工具集不同。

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

- 默认 14 个核心工具 + dakera_discover_tools/dakera_load_tools 按需加载其余工具
- 四档 profile（core/admin/power/all）控制上下文 token 占用
- 向量化 + BM25 混合检索，LoCoMo Recall@20 88.2%（自报基准）
- 文档导入分块为带页码与标题路径引用的记忆

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端跨会话记住用户信息与上下文
- 多 agent 场景下按 agent 命名空间隔离记忆
- 将文档导入为可引用分块记忆供 agent 检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: MCP server for Dakera AI. Gives any MCP-compatible AI agent persistent, queryable memory — with smart token manageme
> L7: Works with Claude, Claude Code, and any MCP-compatible framework.
> L9: Part of Dakera AI — the memory engine for AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "Dakera-AI/dakera-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `93035ec490df` · [字段定义](../../DATASET.md)*
