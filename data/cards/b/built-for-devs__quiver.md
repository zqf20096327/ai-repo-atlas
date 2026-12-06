# built-for-devs/quiver

⭐ 35 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/built-for-devs/quiver) · [官网](https://quivergtm.dev) · 组织维护

**面向技术创始团队的 agentic 开发者营销系统，自托管**

面向开发者工具团队的自托管营销系统，把产品上下文（定位、ICP、信息传递、假设）、客户研究、营销活动、内容与绩效记录连接为可版本化的记录系统。提供 Strategy/Create/Feedback/Analyze/Optimize 五种 AI 会话模式，会话提示由上下文与技能组装生成；通过 MCP（本地 stdio 服务器与远程 HTTP 端点）供 Claude Desktop、Cursor 等客户端读写同一批记录。部署依赖 Supabase（Postgres 与 Auth）、Anthropic API key 与 Vercel，需手动运行数据库迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种 AI 会话模式，提示由版本化产品上下文与固定技能组装
- MCP 工具集按上下文/活动/内容/研究等分组，含 propose_context_update 评审机制
- 公开 Content API 提供已发布内容的 JSON 读取，限流 60 请求/分钟/IP
- 上下文变更走提案队列，人工评审后才改写来源真相

## 适用场景

- 为开发者工具团队沉淀定位与客户研究，供后续 AI 会话复用
- 策划营销活动并管理内容草稿、评审与发布状态
- 通过 MCP 客户端在通话后记录研究或回填活动结果

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Quiver is an open-source, self-hosted **agentic developer marketing system** for technical founders and teams buildi
> L27: The web UI runs Quiver's five AI session modes. MCP clients can work with the same context, campaigns, artifacts, r

## 星数曲线

```mermaid
xychart-beta
    title "built-for-devs/quiver 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-06"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-29 35 → 2026-12-06 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `801fcb57fab0` · [字段定义](../../DATASET.md)*
