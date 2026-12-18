# node9-ai/node9-proxy

⭐ 230 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 设置工具调用访问控制与审批的安全网关**

node9 以单一开源包提供三种使用方式：GitHub Action 扫描 PR 中的 agent 配置风险；本机 CLI 位于 agent 与工具调用之间，对每个调用做放行、拦截或等待人工审批，并记录审计日志；团队模式下提供跨机器的汇总报告与中心化策略。默认拦截 ~/.ssh、~/.aws、.env 读取，内置破坏性 git、无 WHERE 的 SQL、curl|bash 等规则；命令按 shell AST 解析而非文本匹配。可脱机运行，无需账号；另可作为 MCP server 运行。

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

- 以 hook 方式拦截 agent 工具调用：放行/拦截/等待人工审批三种判定
- 凭据监禁：~/.ssh、~/.aws、.env 与私钥读取默认拦截，覆盖所有工具
- shell AST 解析判定命令语义，绕过包装写法仍被识别
- GitHub Action 扫描 PR 中可被利用的 agent 配置，另支持 MCP gateway 与容器沙箱

## 适用场景

- 防止编码 agent 读取本机 SSH 密钥或云凭据
- 破坏性操作（删文件、强推、无 WHERE 的 SQL）先经人工审批
- 在 CI 中扫描 PR 是否引入可被滥用的 agent 配置
- 团队集中查看所有机器上 agent 的操作记录与统一策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L161: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it
> L198: |**MCP gateway**|wrap any MCP server, authorise each tool, and pin tool definitions so a server cannot change them

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 224 --> 230
    line [225, 226, 227, 228, 229, 229]
```

2026-11-19 225 → 2026-12-18 229（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `67b1ed4168a1` · [字段定义](../../DATASET.md)*
