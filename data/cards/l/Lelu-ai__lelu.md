# Lelu-ai/lelu

⭐ 117 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 的工具调用提供策略、人工审批与审计的安全层**

Lelu 是一个本地运行的 agent 安全组件，分两部分：hook 部分通过 setup 命令接入 Claude Code 与 Codex CLI，拦截删除、凭证读取、强制推送、数据外发等操作并转入人工审批；engine 部分通过 HTTP 调用为自建 agent 与 MCP 服务器提供授权决策，支持 YAML、OPA/Rego、Cedar 策略与签名审计日志，审批与 Slack/Teams/PagerDuty 集成。默认以 shadow 模式运行，仅记录不拦截。MIT 许可，可自托管，另提供托管云版本。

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

- hook 接入 Claude Code/Codex，拦截 rm -rf、密钥读取、数据外发等操作
- engine 通过 HTTP 提供 allow/deny/human_review/compute 四种决策，审批绑定到精确调用一次
- 策略支持 YAML、OPA/Rego、Cedar 与参数级 CEL 条件
- 审计日志带签名与哈希链，可重放、导出证据或推送 SIEM

## 适用场景

- 阻止编码 agent 删除主目录或读取 .env、SSH 密钥
- 自建 agent 的敏感操作（如退款）需人工审批
- 对 agent 会话做可验证的审计留痕与 SIEM 接入

## 场景标签

`Agent 框架` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L86: **With the engine, an approval covers one exact call, once**, unless the reviewer chooses to grant more (docs/APPRO
> L93: It's one HTTP call from any language or framework. Lelu sits next to your policy engine and identity provider, not 
> L116: Works with OpenAI, Anthropic, LangChain, LangGraph, CrewAI, Strands Agents, Vercel AI SDK and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 83 --> 120
    line [86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113, 115, 116, 117]
```

2026-12-01 86 → 2026-12-30 117（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b43182319a2d` · [字段定义](../../DATASET.md)*
