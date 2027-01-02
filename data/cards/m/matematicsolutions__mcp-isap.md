# matematicsolutions/mcp-isap

⭐ 12 · JavaScript · MIT · 推送 2026-10-13 · [GitHub](https://github.com/matematicsolutions/mcp-isap) · [官网](https://matematicsolutions.com) · 组织维护

**面向 AI agent 的波兰法律条文 MCP 服务器，接入官方 Sejm ELI API**

该仓库是一个 Model Context Protocol (MCP) 服务器，通过波兰官方 Sejm ELI API 读取 Dziennik Ustaw 与 Monitor Polski 两大官方法规公报，覆盖 1918 年至今 96,000+ 件法规。提供 search_acts、get_act、get_act_text 三个工具，支持按标题/年份/发布方/生效状态检索，返回纯文本分页内容与结构化引用字段（标题、URL、ELI、生效状态等）。以 Node 18+ 实现，stdio 传输，限速 2 req/s，纯 REST JSON 不爬取。面向构建法律类 agent 的开发者，可与任意 MCP 客户端配合。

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

- 3 个 MCP 工具：法规检索、按 ELI 取详情、分页取全文（含文本定位）
- 每次响应附 structuredContent.citations 结构化引用字段
- 统一引用契约，与同系列 mcp-saos/mcp-nsa/mcp-krs 等共享
- 纯 REST JSON API，限速 2 req/s，不爬取

## 适用场景

- 让法律类 AI agent 检索并引用波兰现行法规条文
- 在 MCP 客户端中查询法规生效状态与统一文本版本
- 构建覆盖成文法+判例法+欧盟法的法律工作流

## 场景标签

 · 领域:法律科技/数据接入

## 证据(README 行号)

> L21: MCP server for **Polish legislation** - Dziennik Ustaw (Journal of Laws, DU) + Monitor Polski (MP)
> L64: Patron reads this field automatically and renders it in the UI panel as the section
> L115: This connector queries its source live. It is one of the Polish and EU source connectors bundled in PATRON and wor

## 星数曲线

```mermaid
xychart-beta
    title "matematicsolutions/mcp-isap 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-31 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d5eca5b99953` · [字段定义](../../DATASET.md)*
