# node9-ai/node9-proxy

⭐ 228 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 工具调用提供访问控制与审计的安全网关**

node9 位于 agent 与其工具调用之间，对每次调用判定允许、拦截或挂起待审批，并记录审计日志。默认拦截读取 ~/.ssh、~/.aws、.env 及私钥，对破坏性 git、无 WHERE 的 SQL、curl|bash、未授权 sudo 挂起等待人工批准；命令以 shell AST 解析而非文本匹配。提供 CLI 本地防护（离线可用、无需账号）、GitHub Action 仓库扫描、团队仪表盘三种接入方式，也可作为 MCP server 运行。支持十二种 agent 客户端与任意 MCP 服务器。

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

- 拦截/挂起/放行三种策略：凭证文件默认拦截，破坏性操作挂起待审批
- shell AST 解析判定，包装命令不绕过规则
- 三种接入：本地 CLI、GitHub Action PR 扫描、团队仪表盘
- 可作为 MCP server 暴露状态、审计记录与策略解释

## 适用场景

- 防止被入侵的 agent 读取 SSH 密钥与云凭证
- 在 agent 会话中审批危险操作（删文件、force push）
- CI 中扫描 PR 是否可劫持仓库内的 agent
- 团队集中查看所有机器上 agent 的操作记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L151: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 224 --> 229
    line [225, 226, 227, 228, 228]
```

2026-11-14 225 → 2026-12-13 228（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a314f0ba4c6c` · [字段定义](../../DATASET.md)*
