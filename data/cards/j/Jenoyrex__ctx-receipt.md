# Jenoyrex/ctx-receipt

⭐ 3 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/Jenoyrex/ctx-receipt) · [官网](https://www.npmjs.com/package/ctx-receipt) · 个人维护

**为 AI 编码 agent 统计预加载上下文 token 的 CLI 工具**

一个 Node.js CLI：扫描项目与用户主目录配置，找出 Claude Code、Codex CLI、Cursor、Gemini CLI 各自在首次提示前会加载的规则文件、技能清单、自定义 agent 与 MCP 工具定义，用 o200k_base tokenizer 离线估算 token 数并输出收据式报告，支持 JSON/Markdown/SVG 输出与 GitHub Action 在 CI 中做预算检查。自身无网络调用、无遥测；计数为估算值，MCP 仅测 stdio 服务器，远程服务器与各 agent 系统提示不计入。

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

- 跨 4 个 agent 统一视图统计预加载上下文 token（离线 o200k_base 估算）
- 区分始终加载与按需加载，含规则 @ 导入、技能清单、MCP 工具 schema
- --mcp 启动 stdio MCP 服务器测量工具定义，且不打印任何 API key
- 提供 GitHub Action 与 shields.io 徽章，在 PR 中检查上下文预算

## 适用场景

- 在 CI 里限制 CLAUDE.md 或新增 MCP server 带来的上下文膨胀
- 同时使用多个编码 agent 时比较各自的上下文开销
- 检查项目里新加的技能或规则文件会加载多少 token

## 场景标签

 · 领域:AI 编码工具链/开发者工具

## 证据(README 行号)

> L16: several MCP servers, nothing shows you what that costs in one place. `ctx-receipt` scans your
> L17: project and your home config, finds what each agent would load, and prints a receipt.
> L59: Requires Node.js 20 or later. ctx-receipt itself makes no network calls, collects no telemetry,

## 星数曲线

```mermaid
xychart-beta
    title "Jenoyrex/ctx-receipt 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7fb8ebdec008` · [字段定义](../../DATASET.md)*
