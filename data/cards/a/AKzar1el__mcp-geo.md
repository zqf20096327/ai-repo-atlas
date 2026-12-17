# AKzar1el/mcp-geo

⭐ 67 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AKzar1el/mcp-geo) · [官网](https://geo-mcp.digestseo.com/audit) · 组织维护

**自托管 MCP 服务器：追踪品牌在七个 AI 搜索面中的提及与引用**

以 MCP 服务器形式运行的品牌可见性测量工具，供 SEO 从业者与代理商使用。用户通过 MCP 客户端调用 track_brand、refresh_brand、check_visibility 等工具，创建追踪问题、向已配置引擎发起扫描并查看各引擎提及分数、引用记录与证据摘录。提供分数不确定度区间、提示集可比性警告、竞品对比与历史趋势查看。使用用户自己的各引擎 API key 扫描，可能产生费用；无 key 的引擎被跳过。可本地 stdio 运行，亦可自托管远程部署。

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

- MCP 工具链：track_brand/refresh_brand/check_visibility/get_citations 等追踪与核查流程
- 分数不确定度区间与提示集可比性、配置可比性警告
- 竞品对比支持历史窗口与仅活跃提示集两种口径
- 本地 stdio 运行，数据与扫描历史存于本机

## 适用场景

- SEO 从业者监测品牌在多个 AI 搜索引擎中的提及情况
- 代理商为客户生成 AI 可见性审计报告并核对证据
- 对比竞品在 AI 回答中的提及与链接出现频率

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: **mcp-geo** is a free, self-hostable MCP server for measuring brand mentions and, where providers return them, sour
> L53: Runs locally over stdio with your own API keys. Brands, scan history, and cached responses are stored on your machi
> L55: **Runtime:** Node.js 22.13+ (CI exercises Node 22 and 24).

## 星数曲线

```mermaid
xychart-beta
    title "AKzar1el/mcp-geo 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 37 --> 69
    line [39, 40, 51, 55, 54, 59, 60, 62, 64, 65, 66, 67]
```

2026-11-18 39 → 2026-12-17 67（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `053feac707b9` · [字段定义](../../DATASET.md)*
