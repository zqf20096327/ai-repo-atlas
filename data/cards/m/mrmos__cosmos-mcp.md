# mrmos/cosmos-mcp

⭐ 30 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/mrmos/cosmos-mcp) · [官网](https://www.npmjs.com/package/cosmos-mcp) · 个人维护

**让 AI 客户端搜索 Cosmos 并构建 moodboard 的 MCP 服务器**

非官方的 cosmos.so MCP 服务器：让 Claude、Cursor 等本地 MCP 客户端通过 36 个工具搜索与浏览 Cosmos 的图片内容，并以浏览器会话令牌登录后保存元素、创建和管理 moodboard 集合。搜索浏览无需账号，保存类操作需通过 DevTools 提取 bearer token 登录。Cosmos 官方不提供 API，本项目调用其网页私有 API，接口变更时服务器会失效；项目与 Cosmos 无官方关联。npm 包分发，Claude Desktop 另提供 .mcpb 扩展。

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

- 36 个 MCP 工具，其中 18 个无需登录即可搜索与浏览
- 用浏览器会话 token 登录后可保存元素并创建私有集合
- 内置 moodboard 提示词，按 brief 自动生成并保存 moodboard
- 以图卡形式向模型展示检索到的图片

## 适用场景

- 让 Claude/Cursor 从 Cosmos 检索图片素材做视觉参考
- 对话式生成 moodboard 并保存到 Cosmos 私有集合
- 整理一周内保存的图片并自动归入合适集合

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: cosmos-mcp lets an AI agent search cosmos.so and build moodboards there. Cosmos is a site where people collect image
> L118: 18 of the 36 tools work signed out. The tools with "Yes" in the Sign-in column need a credential. If you call one 
> L195: - Which clients does it support? Any MCP client that starts servers as a local command.

## 星数曲线

```mermaid
xychart-beta
    title "mrmos/cosmos-mcp 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 31
    line [18, 19, 21, 22, 23, 24, 25, 26, 28, 30, 30]
```

2026-11-25 18 → 2026-12-24 30（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6130df3393fd` · [字段定义](../../DATASET.md)*
