# YGao2005/scholar-feed-mcp

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/YGao2005/scholar-feed-mcp) · [官网](https://www.scholarfeed.org) · 个人维护

**面向 LLM 用户的 CS/AI 论文检索 MCP 服务器：排名、引文图谱与全文**

以 MCP 服务器形式提供论文检索服务：收录 600k+ CS/AI/ML arXiv 论文并每日更新，支持按相关性、引用数、引用速度排序，提供 1100 万+ 边的引文图谱正向/反向追溯、按节读取全文、BibTeX 导出、768 维 Gemini 文本嵌入，共 28 个工具；另含保存/收藏/订阅监视等需 API key 的账户功能。本地经 npx 运行 stdio 服务器，或直接使用托管 URL；匿名额度 200 次/月，免费 key 500 次/月。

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

- 28 个 MCP 工具：搜索、详情、引文图、全文、嵌入、账户库
- 600k+ 论文每日更新，含 LLM 生成的摘要与新颖度评分
- 引文图谱双向追溯与 check_drift 方法淘汰检查
- 提供托管 Streamable HTTP 端点，无需安装即可接入

## 适用场景

- 在 Claude Code 或 Cursor 中检索并综述某方向近期论文
- 从一篇 arXiv 论文出发追溯引文脉络并导出 BibTeX
- 监视某研究领域每周新论文趋势
- 为研究项目建立论文收藏与每日邮件摘要

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: # Scholar Feed MCP Server
> L10: Research paper search with ranking and citation tracking, for LLM engineering and academic research, without leavin
> L151: Scholar Feed is a standard stdio MCP server, so any other MCP-compatible client works with the standard block too.

## 星数曲线

```mermaid
xychart-beta
    title "YGao2005/scholar-feed-mcp 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39167ec5f785` · [字段定义](../../DATASET.md)*
