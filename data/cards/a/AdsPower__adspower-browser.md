# AdsPower/adspower-browser

⭐ 175 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AdsPower/adspower-browser) · [官网](https://www.adspower.com/) · 组织维护 · 中文 README

**为 AI agent 提供 AdsPower 浏览器 Local API 的 Skill/MCP/CLI 接入工具**

AdsPower 官方发布的接入层，将 AdsPower 客户端 Local API 暴露为三类形态：面向 Claude Code/Codex/Cursor/OpenCode 等编程 agent 的 Skill、可被多家客户端注册的 MCP 服务器（npm 包 local-api-mcp-typescript）、以及独立运行的 CLI（npm 全局安装，不与 AdsPower 客户端共享缓存）。依赖 AdsPower 客户端与 Node 18+，API 可用性随客户端版本递增，默认端口 50325，支持 headless 模式与 Docker Compose 运行。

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

- 以 npx skills add 方式为 Claude Code/Codex/Cursor/OpenCode/Gemini GL 安装 Skill
- 提供 MCP 服务器（local-api-mcp-typescript），支持 Claude Code/Codex/Cursor/OpenCode 的插件或手动注册
- CLI 完全独立于 AdsPower 客户端运行，并支持以 headless 模式操作客户端
- 提供 docker-compose 方式运行 CLI

## 适用场景

- 让 AI agent 通过 MCP 调用 AdsPower Local API 管理浏览器环境
- 用 CLI 独立启动和操作 AdsPower 而不依赖客户端缓存
- 通过 headless 模式在服务器上自动化 AdsPower 客户端操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # AdsPower Skill & MCP & CLI
> L21: ## AdsPower CLI
> L23: The AdsPower CLI is completely isolated from the AdsPower client, runs independently, and does not share local cach
> L40: ### AdsPower MCP

## 星数曲线

```mermaid
xychart-beta
    title "AdsPower/adspower-browser 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 161 --> 176
    line [162, 163, 164, 166, 168, 170, 171, 174, 175, 175]
```

2026-12-02 162 → 2026-12-31 175（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d276ad40caf5` · [字段定义](../../DATASET.md)*
