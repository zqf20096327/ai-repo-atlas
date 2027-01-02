# node9-ai/node9-proxy

⭐ 233 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 的工具调用提供访问控制与审计的安全网关**

node9 以三种形态交付：GitHub Action 扫描 PR 中的 agent 配置风险；本机 CLI 挂在 agent 的 hook 前拦截每次工具调用（允许、阻止或等待人工批准）；团队版汇总 OWASP Agentic Top 10 报告。默认阻止读取 ~/.ssh、~/.aws、.env 与私钥，破坏性 git、无 WHERE 的 SQL、curl|bash、未授权 sudo 需人工批准；命令按 shell AST 解析而非文本匹配。支持 MCP server 形态、DLP/PII 检测、egress 白名单、容器沙箱、Python SDK。本地保护无需账户可离线运行。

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

- 拦截 agent 每次工具调用：允许、阻止或等待人工批准，决定写入审计记录
- 按 shell AST 解析命令，阻止对 ~/.ssh、~/.aws、.env 与私钥的读取
- 支持 12 种 agent 与任意 MCP server，并可作为 MCP server 供 agent 查询状态与策略
- GitHub Action 扫描每个 PR 中的 agent 配置风险，无需安装与账户

## 适用场景

- 防止被入侵的 npm 包驱动机器上的 AI agent 窃取 SSH 密钥与云凭据
- 团队集中审批 agent 发起的危险操作并留存记录
- CI 中扫描仓库工作流是否可被外人劫持 agent
- 约束 agent 对 Postgres/MongoDB/Kubernetes 等服务的操作范围

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L36: Works with **Claude Code · Codex CLI · Antigravity (agy) · GitHub Copilot CLI · Gemini CLI · Grok Build (Cursor) · 
> L169: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 225 --> 234
    line [226, 227, 228, 229, 230, 231, 232, 233, 233]
```

2026-12-03 226 → 2027-01-02 233（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2f11c5903d80` · [字段定义](../../DATASET.md)*
