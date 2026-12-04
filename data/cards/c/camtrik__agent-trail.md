# camtrik/agent-trail

⭐ 49 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/camtrik/agent-trail) · [官网](https://camtrik.github.io/agent-trail/) · 个人维护

**本地仪表盘：查看 AI 编码代理的会话历史与 token 成本**

本地运行的 AI 编码代理可观测性仪表盘，读取 Claude Code、Codex、OpenCode、OpenClaw、Qoder 等工具在本地产生的 JSONL/SQLite 会话文件，聚合展示 token 用量、估算成本、按天/会话/项目/模型的分解，并支持逐轮回放会话（含工具调用参数与输出、子代理嵌套树、注入上下文、逐轮 token 计量）。附带 local-session-search 技能，让编码代理通过本地 API 检索历史会话。数据仅在本机解析，仪表盘为只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多代理的 token 用量与估算成本，按日/会话/项目/模型分解
- 会话逐轮回放：工具调用输入输出、子代理嵌套树、注入上下文
- 内置 local-session-search 技能，代理可通过本地 API 搜索历史会话
- 本地 only，不联网，仪表盘只读不重放执行

## 适用场景

- 查看我的多个编码代理一周花了多少 token 和钱
- 回放某次失败的代理运行，定位是哪个工具调用出错
- 让代理帮我找之前调试 WebSocket 的那个会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **A local AI coding agent observability dashboard for Claude Code, Codex, OpenCode, OpenClaw, Qoder, and Command Cod
> L7: Track token usage, estimated cost, tool calls, subagent trees, and replay full coding-agent sessions from local JSON

## 星数曲线

```mermaid
xychart-beta
    title "camtrik/agent-trail 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-23", "2026-11-30", "2026-12-04"]
    y-axis "stars" 39 --> 50
    line [40, 42, 44, 45, 46, 49, 49]
```

2026-11-01 40 → 2026-12-04 49（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `4027956099e6` · [字段定义](../../DATASET.md)*
