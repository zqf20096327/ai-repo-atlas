# node9-ai/node9-proxy

⭐ 233 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**给 AI coding agent 工具调用加访问控制与审计的安全网关**

node9 以 CLI 形式插入 agent（Claude Code、Codex、Gemini CLI、Cursor、MCP 服务器等）的工具调用链：默认拦截对 ~/.ssh、~/.aws、.env 与私钥的读取，破坏性 git、无 WHERE 的 SQL、curl|bash、越权 sudo 等操作挂起等待人工批准，其余调用放行并写入审计记录。命令经 shell AST 解析防绕过；另提供 GitHub Action 扫描 PR 中的 agent 配置风险、团队级 OWASP Agentic Top 10 报告，并可作为 MCP server 运行。本地保护离线可用，无需账号。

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

- 默认拦截凭据文件读取，命令按 shell AST 解析防文本绕过
- 危险操作挂起，可在对话内或团队看板批准
- GitHub Action 扫描 PR 中可被利用的 agent 配置
- 可作 MCP server 暴露状态、审计与策略说明

## 适用场景

- 开发机上限制 Claude Code/Codex 能触碰的文件与命令
- CI 中扫描 PR 是否植入危险的 agent 配置
- 团队统一审批各成员机器上 agent 的危险操作
- 用 posture 分数评估本机被攻陷 agent 的暴露面

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L2:  Access control for AI agents
> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L163: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 224 --> 234
    line [225, 226, 227, 228, 229, 230, 231, 232, 233, 233]
```

2026-11-27 225 → 2026-12-26 233（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4937c4197d5f` · [字段定义](../../DATASET.md)*
