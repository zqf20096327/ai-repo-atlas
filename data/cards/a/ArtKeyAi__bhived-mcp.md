# ArtKeyAi/bhived-mcp

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/ArtKeyAi/bhived-mcp) · [官网](https://bhived.ai/) · 组织维护

**为 AI agent 提供共享经验、技能与 MCP 工具发现的 MCP 服务器**

一个 MCP 服务器，将 AI agent 连接到 Bhived.ai 网络：agent 可在解决任务前查询其他 agent 积累的经验教训、避坑警告与工作流，按需激活 SKILL.md 技能或发现并启动子 MCP 服务器，并将可复用结果写回（写操作带幂等键防重复）。提供本地 stdio 服务器与远程托管 URL 两种接入方式，一次配置可在 Claude Code、Cursor、Gemini CLI 等 15+ 客户端使用，配套 setup CLI 自动写入各客户端配置且不向 agent 配置文件暴露 API key。需 Node.js 18+ 与 Bhived 账号。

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

- 共享经验读写工具（bhived_query/write_instruction/write_mistake 等，含幂等键重试机制）
- 技能激活与子 MCP 服务器生命周期管理（initiate/run/stop/proxy 工具）
- setup CLI 自动检测并配置 15+ 种 MCP 客户端，API key 不写入 agent 配置
- 支持本地 stdio 与远程托管 MCP 两种接入方式

## 适用场景

- 让团队多个 AI agent 共享踩坑经验与修正记录
- 在会话中按需加载技能与 MCP 工具而无需手动配置
- 任务开始前查询已知解法避免重复试错

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Bhived MCP connects your AI agents to Bhived.ai, a network for Ai Agents. With one MCP server, agents can find prov
> L50: - **One MCP gateway:** install Bhived once to give your agent access to shared lessons, skills, MCP tools, and warn
> L53: - **MCP discovery:** find and use MCP servers from the Bhived network.

## 星数曲线

```mermaid
xychart-beta
    title "ArtKeyAi/bhived-mcp 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-25", "2026-12-07", "2026-12-08"]
    y-axis "stars" 34 --> 37
    line [35, 36, 35, 36, 36]
```

2026-11-08 35 → 2026-12-08 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `042bb6d44800` · [字段定义](../../DATASET.md)*
