# btsouth/toolport

⭐ 249 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/btsouth/toolport) · [官网](https://toolport.app) · 组织维护

**为多编码 agent 用户提供统一的配置检查与 MCP 网关**

面向同时使用多个编码 agent（Claude Code、Codex、Cursor、OpenCode 等）的开发者：一条 npx 命令扫描各 agent 的 MCP 配置差异、明文密钥、skills/rules 链接失效与首回合 token 占用；配套桌面应用与本地 MCP 网关提供密钥入系统钥匙串、工具定义 pin 与注入检测、统一服务器入口及 token 削减（搜索工具与 Code Mode）。支持 40+ 客户端，CLI 可在 CI 中以退出码 2 标记需处理项。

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

- npx @toolport/cli 一条命令检查多个 agent 的密钥、MCP 漂移与 skills 链接
- 本地 MCP 网关：一次添加服务器，多个 agent 经单一入口访问
- 工具定义 pin、变更标记与 Ask/Strict 安全级别，密钥存入 OS 钥匙串
- toolport usage 离线读取本地 transcript，输出 token 构成与 cache 中断

## 适用场景

- 检查多个编码 agent 配置里的明文 API key 并移入钥匙串
- 统一管理各 agent 的 MCP 服务器配置，避免漂移
- 分析 agent 每回合 token 去向并削减上下文占用
- 在 CI 中用 scan --check 拦截需要处理的配置问题

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L10: **One setup for every coding agent.**
> L124: - **A local gateway for MCP.** Add a server once and every agent reaches it through
> L105: Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Copilot CLI, VS Code, Zed, Cline,

## 星数曲线

```mermaid
xychart-beta
    title "btsouth/toolport 星数(近 12 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 237 --> 250
    line [238, 239, 240, 241, 242, 243, 245, 246, 247, 248, 249, 249]
```

2026-11-10 238 → 2026-12-09 249（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3836740529dc` · [字段定义](../../DATASET.md)*
