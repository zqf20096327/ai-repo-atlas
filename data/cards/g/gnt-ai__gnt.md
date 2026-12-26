# gnt-ai/gnt

⭐ 31 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/gnt-ai/gnt) · [官网](https://docs.gntai.dev) · 组织维护

**让 AI agent 执行动作前先检查公司规则的 MCP 守门服务**

gnt 在本地以 Docker 部署一套 MCP 服务，agent 在执行退款、删除、联系客户等动作前调用 check_action，按已批准的规则文件得到 allowed/blocked/needs_human 判定。规则以 markdown 文件存放在用户自己的仓库，通过普通 PR 合并即完成批准，每条规则可追溯到 git 文件与对应 PR。提供语义检索规则、规则溯源查询、技能包管理等 5 个 MCP 工具；默认 fail-closed，无规则覆盖或检索失败即返回 needs_human。规则提取默认走云模式（Anthropic API），也支持本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 端点提供 5 个工具，check_action 返回 allowed/blocked/needs_human 判定并引用规则出处
- 规则以 markdown+YAML frontmatter 存于用户仓库，PR 合并即批准
- fail-closed 设计：无规则覆盖或检查失败时返回 needs_human
- 自托管部署，无托管版与付费层

## 适用场景

- 让团队的所有 agent 在执行退款、删除等操作前经过公司规则检查
- 将 agent 行为规范的审批流程接入现有 PR 审查机制
- 审计某个 agent 动作被允许或阻止时依据的是哪条规则

## 场景标签

 · 领域:LLM 基础设施/agent 治理

## 证据(README 行号)

> L9: Run the setup below once and every agent your team runs has a **git-native rulebook** it has to check over **MCP** b
> L92: |`check_action`|Checks a described action against your approved rules before an agent takes it. Returns `allowed`, 
> L179: gnt is Apache-2.0. Run it locally with your own keys. There's no hosted version and nothing to sign up for.

## 星数曲线

```mermaid
xychart-beta
    title "gnt-ai/gnt 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-25 31 → 2026-12-26 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `94e23814211a` · [字段定义](../../DATASET.md)*
