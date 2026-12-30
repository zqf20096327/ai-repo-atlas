# xapi-labs/xapi-cli

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xapi-labs/xapi-cli) · [官网](https://xapi.to) · 组织维护 · 中文 README

**面向 AI agent 的 xAPI 命令行工具：发现并调用各类 API**

xapi-to 是一个基于 Node.js 18.17+ 的命令行工具，供用户或 AI agent 从终端发现并调用 xAPI 平台上的内置 capabilities 与第三方 API，覆盖社交、搜索、域名/DNS、加密货币、RPC、AI 服务等类别。支持 npx 直接运行；可通过 skills 安装包向 Cursor、Claude Code 等 agent 注入使用技能；提供 API key 注册与 profile 管理、结构化错误输出、SSE 流式转发、异步任务轮询，以及 provider 流程（从 OpenAPI 导入、配置定价、发布到账单查询）。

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

- npx 免安装运行，提供 xapi/xapi-provider/xapi-workers 三个可安装技能包
- 统一接口发现并调用内置 capabilities 与第三方 API，支持分类与排序搜索
- 结构化权限错误（API_KEY_SCOPE_MISSING/IP_NOT_ALLOWED）与 --format json 输出
- provider 流程：OpenAPI 导入、默认定价填充、preview 测试与账单查询

## 适用场景

- 让 AI agent 通过 CLI 直接调用社交/搜索/加密行情等 API
- API 提供方从 OpenAPI 规范导入并发布服务、配置计费
- 对长耗时任务做 poll/wait 异步轮询管理

## 场景标签

 · 领域:开发者工具/API 基础设施

## 证据(README 行号)

> L3: Agent-friendly command-line interface for xAPI — discover and call capabilities and APIs from your terminal or AI ag
> L18: Paste into Cursor, Claude Code, or any agent that supports skills:
> L24: This installs the bundled `xapi` skill, which teaches the agent

## 星数曲线

```mermaid
xychart-beta
    title "xapi-labs/xapi-cli 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8d3bb8bb3354` · [字段定义](../../DATASET.md)*
