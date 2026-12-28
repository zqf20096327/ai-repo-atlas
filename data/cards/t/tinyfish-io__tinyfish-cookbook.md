# tinyfish-io/tinyfish-cookbook

⭐ 2,376 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tinyfish-io/tinyfish-cookbook) · [官网](https://tinyfish.ai) · 组织维护

**开发者用 TinyFish web agent 构建应用的示例与配方合集**

围绕 TinyFish（Search/Fetch/Agent/Browser 四个端点）整理的示例项目仓库：收录多个独立可运行的 recipe（比价、行程发现、市场情报、招标检索等）、n8n 工作流 JSON、以及供编码 agent 使用的 SKILL。接入方式包括 REST API、MCP server、CLI、Python/TypeScript SDK。Search 与 Fetch 端点免费，Agent 与 Browser 按量计费；使用需在 agent.tinyfish.ai 注册获取 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个分层端点：Search（<0.5s）、Fetch（URL 转 markdown/JSON/HTML）、Agent（自然语言目标）、Browser（托管云浏览器）
- Search 与 Fetch 端点免费提供，无需信用卡
- 提供 MCP server 可接入 Claude Code、Cursor、Codex、ChatGPT desktop 等客户端
- 提供 Python 与 TypeScript SDK，功能覆盖全部端点

## 适用场景

- 让 agent 搜索实时网页或读取无 API 站点的内容
- 参考现成 recipe 构建比价、信息聚合等多步浏览器自动化应用
- 把 TinyFish 作为检索层接入已有的 MCP 兼容客户端
- 用 n8n 工作流做定时网页监控与汇总推送

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: Welcome to the **TinyFish Cookbook!** A growing collection of recipes, demos, and automations built on TinyFish — t
> L122: Each folder is a standalone project. Categorized below by what they do, not what's under the hood.

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-cookbook 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2334 --> 2379
    line [2337, 2341, 2343, 2344, 2345, 2347, 2348, 2350, 2352, 2358, 2359, 2360, 2361, 2364, 2365, 2369, 2371, 2372, 2374, 2375, 2374, 2376, 2375, 2376]
```

2026-11-29 2,337 → 2026-12-28 2,376（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ad68d0999896` · [字段定义](../../DATASET.md)*
