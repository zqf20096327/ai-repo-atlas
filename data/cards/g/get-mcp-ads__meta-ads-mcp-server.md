# get-mcp-ads/meta-ads-mcp-server

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/get-mcp-ads/meta-ads-mcp-server) · [官网](https://www.getmcpads.com/tools/meta-ads) · 组织维护

**面向 MCP 客户端的 Meta 广告账户查询与修改工具服务器**

以 MCP 服务器形式连接 Meta（Facebook/Instagram）广告平台：提供 42 个读取工具（广告系列、洞察、受众、像素、A/B 测试等，190 项指标、56 种拆分维度）和默认关闭的 24 个写入工具（状态、预算、排期、建系列）。写入采用 preview-first 机制，需二次 confirm 调用才生效，新建系列强制 PAUSED。内置查询兼容性矩阵，可将无效的指标/拆分组合拆分为多次有效 API 调用并合并结果。需 Node.js 22/24/26 指定以上版本，并要求自备含 ads_read 权限的 Meta 访问令牌，通过 stdio MCP 与 Claude Desktop、Claude Code、Cursor 等客户端配合运行；托管版为独立产品，本仓库为本地 standalone 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个读取工具覆盖广告系列、洞察、受众、像素、目录与 A/B 测试
- 24 个写入工具默认关闭，每次写入先返回预览、需 confirm:true 才生效
- 查询规划器内置兼容性矩阵，拆分无效请求并合并结果
- meta_health_check 诊断令牌权限而不暴露令牌

## 适用场景

- 在 Claude Desktop 或 Cursor 中用自然语言查询广告系列表现
- 让 AI 助手准备预算与状态调整并人工确认后应用
- 诊断访问令牌的权限覆盖与可用广告账户

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L21: **42 read tools** · **24 write tools**, disabled by default.
> L23: Run locally with your own platform credentials and a client that supports stdio MCP, such as Claude Desktop, Claude
> L51: |**24 write tools**|Off by default. Status, budgets, schedules, renames, campaign creation. Each one **previews bef

## 星数曲线

```mermaid
xychart-beta
    title "get-mcp-ads/meta-ads-mcp-server 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6c45d2b76ade` · [字段定义](../../DATASET.md)*
