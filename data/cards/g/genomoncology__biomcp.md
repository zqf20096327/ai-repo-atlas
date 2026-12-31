# genomoncology/biomcp

⭐ 713 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/genomoncology/biomcp) · [官网](https://biomcp.org/) · 组织维护

**面向生物医学研究的 MCP 服务器与 CLI：供 AI 客户端检索基因/药物/试验/文献记录**

BioMCP 提供基因、变异、药物、临床试验、文章等来源记录的检索，明示不做治疗决策、不运行生物信息学工具。以 CLI（biomcp get/search/serve）与 MCP 服务器两种形态提供，通过 search_tools/call_tool 两个工具接入 Claude、ChatGPT 等客户端；支持托管服务（biomcp.org/mcp）、Claude Desktop 桌面扩展（.mcpb）、本地 CLI 连接与 --tool-mode single 兼容模式。安装支持脚本、PyPI、Homebrew 与容器；商业使用前需配置本地来源排除。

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

- 检索基因、变异、药物、临床试验、文章等来源记录
- 以 MCP 服务器暴露 search_tools/call_tool 两个工具
- 托管服务、Claude Desktop 扩展、本地 CLI 三种接入方式
- 支持 --format md 与 JSON 输出、分页与歧义身份解析

## 适用场景

- 在 Claude/ChatGPT 中检索 AKT1 E17K 相关的 PubMed 文献
- 按条件（如黑色素瘤）查找注册临床试验
- 本地终端查询 KRAS 等基因的标识符与记录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: BioMCP retrieves source records about genes, variants, drugs, trials, articles and more for biomedical research. It 
> L9: Once connected, BioMCP lists two tools: `search_tools` finds BioMCP tools by task and loads their input schemas, and

## 星数曲线

```mermaid
xychart-beta
    title "genomoncology/biomcp 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 685 --> 715
    line [687, 689, 690, 691, 692, 693, 694, 700, 701, 704, 706, 708, 710, 713, 713]
```

2026-12-02 687 → 2026-12-31 713（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5a1b815faa9a` · [字段定义](../../DATASET.md)*
