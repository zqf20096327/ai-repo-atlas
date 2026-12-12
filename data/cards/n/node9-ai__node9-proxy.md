# node9-ai/node9-proxy

⭐ 228 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**AI agent 工具调用的访问控制与安全审计网关**

以 CLI、GitHub Action 与团队仪表盘三种形态提供 AI agent 安全控制：CLI 通过 agent hook 拦截每次工具调用，按规则放行、拦截或等待人工审批；Action 扫描仓库中的 agent 配置（workflows、MCP 服务器、指令文件）报告可被利用的风险点；团队模式汇总多机审计记录与 OWASP Agentic Top 10 报告。命令经 shell AST 解析判定，默认拦截 ~/.ssh、~/.aws、.env 读取，本地模式离线运行，需 Node.js 22+。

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

- 以 hook 方式拦截 agent 工具调用：放行/拦截/人工审批三态判定
- shell AST 解析命令语义，防止包装绕过凭据读取规则
- GitHub Action 扫描 PR 中可被利用的 agent 配置
- 可作为 MCP server 运行，供 agent 查询状态、审计记录与策略

## 适用场景

- 阻止 AI 编程助手读取 SSH 密钥与云凭据等敏感文件
- 删除文件、破坏性 git 操作等高风险动作先人工审批
- 团队集中查看各机器 agent 行为记录与安全态势
- CI 中扫描 PR 引入的可被劫持的 agent workflow

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L149: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-28", "2026-12-10", "2026-12-12"]
    y-axis "stars" 224 --> 229
    line [225, 226, 227, 228]
```

2026-11-13 225 → 2026-12-12 228（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `20256bc3b3e0` · [字段定义](../../DATASET.md)*
