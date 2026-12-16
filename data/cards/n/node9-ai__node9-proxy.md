# node9-ai/node9-proxy

⭐ 229 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**给 AI 编码代理设置访问控制的门卫：拦截、审批、留痕**

node9 是面向 AI 编码代理的开源访问控制工具，以三种形式交付：扫描 PR 中代理配置的 GitHub Action、拦截每次工具调用的本机 CLI，以及团队级 OWASP Agentic Top 10 报告。CLI 挂在代理的 hook 中，默认阻止读取 ~/.ssh、~/.aws、.env 等凭据，破坏性 git、无 WHERE 的 SQL、curl|bash 等操作需人工批准，其余写入审计记录。命令按 shell AST 解析防止绕过；需 Node.js 22+，本地防护离线可用，也可作为 MCP 服务器运行。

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

- 凭据监牢：从每个工具阻止读取 ~/.ssh、~/.aws、.env 与私钥
- 破坏性 git、无 WHERE SQL、curl|bash、越权 sudo 需人工批准
- shell AST 解析判定命令意图，防包装绕过
- GitHub Action 扫描 PR 中可被利用的代理配置，无需账号与密钥

## 适用场景

- 防止被入侵的 npm 包驱动本机 AI 代理窃取 SSH 密钥与云凭据
- 团队集中查看各机器代理操作记录并审批高危动作
- CI 中检查 PR 是否引入可被陌生人操控的代理工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L20: |**On your machine**|The `node9` CLI sits in front of every tool call your agents make: allowed, blocked, or held f
> L151: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 224 --> 230
    line [225, 226, 227, 228, 229, 229]
```

2026-11-17 225 → 2026-12-16 229（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fb08d21acc0a` · [字段定义](../../DATASET.md)*
