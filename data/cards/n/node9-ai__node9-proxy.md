# node9-ai/node9-proxy

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 设置访问控制的网关与扫描工具**

node9 提供 CLI 与 GitHub Action 两种形态：CLI 通过 agent 的 hook 机制拦截每一次工具调用，按规则放行、拦截或转为人工审批；默认阻止读取 ~/.ssh、~/.aws、.env 与私钥，拦截破坏性 git、无 WHERE 的 SQL、curl|bash 等操作，命令经 shell AST 解析。GitHub Action 扫描 PR 中的 agent 配置。支持 Claude Code、Codex CLI、Gemini CLI 等 12 种 agent 及任意 MCP server，可本地离线运行或接入团队 dashboard。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 shell AST 解析的工具调用拦截，支持放行/拦截/人工审批三态
- credential jail 默认阻止所有工具读取 ~/.ssh、~/.aws、.env 与私钥
- 提供 MCP server 形态，agent 可在会话内查询其状态与审计记录
- GitHub Action 扫描 PR 中可被利用的 agent 配置

## 适用场景

- 防止 AI 编码 agent 读取或外传本机凭证与密钥
- 在 CI 中扫描 PR 引入的 agent 配置风险
- 团队集中审批各成员机器上被拦截的高危 agent 操作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L163: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 224 --> 232
    line [225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-24 225 → 2026-12-23 231（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `663c5d868e87` · [字段定义](../../DATASET.md)*
