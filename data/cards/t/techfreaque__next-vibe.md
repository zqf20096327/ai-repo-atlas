# techfreaque/next-vibe

⭐ 20 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/techfreaque/next-vibe) · [官网](https://unbottled.ai) · 个人维护

**端点复用为 Web/CLI/MCP/AI 工具的自托管 TypeScript 框架**

开源 SaaS 框架：一份 TypeScript 端点定义（definition.ts 声明字段、校验、权限、UI 提示）由 Web/原生渲染器、CLI、MCP server、AI 工具注册表和任务调度器共同读取，生成多种运行形态。内置 ai-stream 代理循环，可调用工具并派生子代理（WAIT/DETACH/WAKE_UP 机制）；自托管实例可经已登录的 CLI 使用既有订阅模型。仓库同时附带复式记账、开票、库存、POS 模块和 10 种语言。默认用内嵌 PostgreSQL（PGlite），MIT + GPL-3.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端点定义同时输出 web 页面、CLI 命令、MCP 工具与 AI 工具
- 内置 ai-stream 代理循环，支持子代理派生与 WAIT/DETACH/WAKE_UP 调度
- 可通过已登录的 Claude Code/Codex CLI/Antigravity 复用既有 AI 订阅
- 同一代码库附带复式记账、开票、库存与 POS 模块

## 适用场景

- 自托管多模型聊天平台
- 把已有 API 端点同时暴露为 CLI 与 MCP 工具
- 构建带代理调度的内部 SaaS 应用

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: next-vibe is an open-source SaaS framework that turns one TypeScript endpoint definition into a web page, CLI comman
> L7: - **One endpoint contract.** `definition.ts` declares fields, validation, permissions, and UI hints. `route.ts` conn

## 星数曲线

```mermaid
xychart-beta
    title "techfreaque/next-vibe 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 22
    line [12, 13, 17, 20, 21, 20, 20]
```

2026-12-20 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f313d45299af` · [字段定义](../../DATASET.md)*
