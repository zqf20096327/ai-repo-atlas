# AdsPower/adspower-browser

⭐ 171 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AdsPower/adspower-browser) · [官网](https://www.adspower.com/) · 组织维护 · 中文 README

**让 AI agent 通过 Skill/MCP/CLI 操作 AdsPower Local API**

AdsPower 官方提供的 Skill、MCP 服务器与 CLI 三种接入形式，用于调用 AdsPower Local API 管理浏览器环境。CLI 与 AdsPower 客户端相互隔离、独立运行、不共享本地缓存与内核，并支持 headless 模式操作客户端。README 给出 Claude Code、Codex、Cursor、OpenCode、Gemini、OpenClaw、Hermes 等多个 agent 平台的安装与 MCP 注册命令，配置通过命令行参数、环境变量或默认值三层优先级指定端口与 API key。运行要求本机装有 AdsPower 客户端与 Node 18+。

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

- 提供 Skill、MCP 服务器与 CLI 三种接入形式
- CLI 与 AdsPower 客户端隔离运行，支持 headless 模式
- 覆盖 Claude Code/Codex/Cursor/OpenCode 等多平台的 MCP 注册方式
- 端口配置支持 CLI 参数 > 环境变量 > 默认值三层优先级

## 适用场景

- 让 Claude Code/Cursor 等 agent 通过 MCP 调用 AdsPower Local API
- 用 npm 全局安装的 CLI 独立启动 AdsPower 服务
- 以 headless 模式在服务器环境操作 AdsPower 客户端
- Docker 容器内运行 AdsPower CLI

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # AdsPower Skill & MCP & CLI
> L21: ## AdsPower CLI
> L23: The AdsPower CLI is completely isolated from the AdsPower client, runs independently, and does not share local cach

## 星数曲线

```mermaid
xychart-beta
    title "AdsPower/adspower-browser 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 158 --> 172
    line [159, 161, 162, 163, 164, 166, 168, 170, 171, 171]
```

2026-11-25 159 → 2026-12-24 171（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fed817c9fdd6` · [字段定义](../../DATASET.md)*
