# tallclub/matimo

⭐ 27 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tallclub/matimo) · [官网](http://matimo.dev/) · 组织维护

**给 AI Agent 工具调用加策略门控与人工审批的治理层**

Matimo 在 Agent 与其调用的工具之间放置一个策略引擎：YAML 定义一次工具，即可从 Python、TypeScript、LangChain、CrewAI 或 MCP 运行；每次调用按低/中/高/危四级风险分类，应用确定性安全规则，高风险调用转人工审批，并写入哈希链式审计日志。内置文件/命令/网络抓取等核心工具、10 个 provider 包（129 个工具）与 15 个受治理的元工具，支持 Agent 自建工具但需人工批准后才能生效。Python 3.11+ 与 Node 22.19+ 双 SDK，MIT 许可，公司 ROAIQ 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次 YAML 定义跨 Python/TypeScript/LangChain/CrewAI/MCP 五种运行方式
- 风险四级分类 + 人工审批 + HMAC 签名批准 + 哈希链审计日志
- 15 个元工具让 Agent 在人工与策略引擎监督下自建工具
- 10 个 provider 包共 129 个工具，另有 TypeScript 专属 Composio 目录（449 个工具）

## 适用场景

- 给会调 API、数据库、邮件、shell 的 Agent 加风险门控与审批
- 多框架团队用同一份 YAML 定义统一策略
- 让 Agent 运行时自己写工具但不放行未审计代码
- 企业需要可审计的 Agent 工具调用日志

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Matimo is a governance layer for the tools AI agents call. Define a tool once in YAML; run it from Python, TypeScri
> L109:  The agent calls matimo.execute; the policy gate checks it (approval handler, content validator, risk classifier, 
> L145: |You use|How|Docs|

## 星数曲线

```mermaid
xychart-beta
    title "tallclub/matimo 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-09 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d123016bce93` · [字段定义](../../DATASET.md)*
