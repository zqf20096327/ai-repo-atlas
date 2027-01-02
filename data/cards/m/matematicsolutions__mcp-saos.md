# matematicsolutions/mcp-saos

⭐ 12 · TypeScript · MIT · 推送 2026-10-13 · [GitHub](https://github.com/matematicsolutions/mcp-saos) · [官网](https://matematicsolutions.com) · 组织维护

**面向法律 AI 的波兰判例法 MCP 服务器，提供可核验引用**

基于 Model Context Protocol 的服务器，作为 SAOS（波兰法院公开判例数据库）的连接器，通过 stdio 运行。提供 4 个工具：全文/过滤检索、按案号检索、按 ID 获取判决全文，以及判例状态引证检查——检索后续引用判决并在案号附近扫描背离用语，返回四种判定并附可人工核验的片段。各工具响应附带覆盖范围告警。Node.js >= 18 运行，无 HTTP/JSON 外部依赖，唯一生产依赖为 MCP SDK。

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

- 4 个 MCP 工具：search、get_judgment、search_by_case、saos_cite_check
- saos_cite_check 扫描后续引用判决中的背离用语，返回四种判定并附 ±200 字符核验片段
- 每个工具响应内置数据覆盖范围告警
- 统一 structuredContent.citations 契约，供法律 agent 直接渲染引用面板

## 适用场景

- 让 MCP 客户端检索波兰普通法院、最高法院、宪法法庭判例
- 核验某案号判例是否仍为有效法律依据
- 为法律 agent 生成带来源 URL 的引用列表

## 场景标签

`科研工具` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L21: An MCP (Model Context Protocol) server for Polish case law - a connector to
> L24: Part of the MateMatic "Polish legal AI" project. It runs as a separate process
> L149: This connector queries its source live. It is one of the Polish and EU source connectors bundled in PATRON and wor

## 星数曲线

```mermaid
xychart-beta
    title "matematicsolutions/mcp-saos 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-31 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d0b4092fc8e9` · [字段定义](../../DATASET.md)*
