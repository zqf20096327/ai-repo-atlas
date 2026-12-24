# ZenyaDAR/PlayGuard

⭐ 25 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ZenyaDAR/PlayGuard) · [官网](https://playguard.dev/) · 个人维护

**MCP 代理服务器：单连接运行多个上游 MCP 并压缩其 token 开销**

在 MCP 客户端配置中添加一个 playguard 条目，即可在单一连接下运行 Playwright、Figma、Chrome DevTools、Shopify Dev、Context7 等上游 MCP 并暴露全部工具。响应经代理层优化：紧凑/增量/UNCHANGED 快照、Figma 树裁剪、快照与文档缓存、死会话与崩溃上游的自动恢复、截图策略（warn/redirect/block/allow），并把每次调用写入 NDJSON 日志供 `npm run analyze` 统计节省的 token。Playwright MCP 内置随装，其余上游由环境变量按需启动。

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

- 单一 MCP 连接聚合多个上游，坏掉的可选上游只移除自身工具
- 快照压缩 70–90%：紧凑/增量/UNCHANGED、section/around/depth 过滤
- 会话恢复：重启 Playwright MCP、还原 URL 并透明重试
- 自带工具：axe-core 无障碍审计与 Figma 节点 vs 实时 DOM 对比

## 适用场景

- 让 agent 自动化浏览网页时减少快照占用的上下文
- 在 Claude Code/Cursor 中一次配置接入多个 MCP 服务器
- 对浏览器自动化中的截图行为执行策略管控
- 审计页面的 WCAG 无障碍问题并获取修复建议

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **A proxy MCP: one MCP server in your client config that runs several MCP servers under the hood, exposes all their 
> L11: You add `playguard` to your MCP client once. Which upstream MCPs it starts is decided by environment variables in t
> L21: Works with Claude Code, Claude Desktop, Cursor, Codex, or any MCP-compatible agent.

## 星数曲线

```mermaid
xychart-beta
    title "ZenyaDAR/PlayGuard 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-25 24 → 2026-12-24 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb2b5cd3b1dc` · [字段定义](../../DATASET.md)*
