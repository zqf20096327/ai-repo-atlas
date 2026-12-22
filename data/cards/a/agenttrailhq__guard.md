# agenttrailhq/guard

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/agenttrailhq/guard) · [官网](https://www.agenttrail.sh) · 组织维护

**为 Claude Code/Cursor/Codex CLI 工具调用提供本地护栏检查的 CLI**

AgentTrail Guard 是一个开源 CLI，接入编码代理的 hooks，在每次工具调用执行前将其与 80 条可检视的护栏规则匹配，按规则返回阻止、请求人工批准或警告三种决策；无匹配时走代理原有权限流程。规则以纯数据形式存放在独立的 guardrails 规则库中，覆盖 working-tree、destructive-data、prod-infra、secret-exposure 等 11 个包。本地运行、无需账号、默认无网络调用；使用规则匹配而非 LLM 审查，内部错误时 fail open。需要 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 80 条护栏规则、11 个规则包，默认 13 block/55 ask/12 warn
- 接入 Claude Code、Cursor、Codex CLI 的 hooks，多代理共享同一规则集
- 规则匹配而非 LLM 审查，默认本地运行、无账号、默认无网络调用
- guardrails allow 可对单条规则添加窄命令例外；scan 将过往会话转为 HTML 报告

## 适用场景

- 阻止编码代理执行 git reset --hard、rm -rf 等破坏性命令
- 在代理读取 .env 或输出密钥时给出警告
- 拦截 terraform apply -auto-approve 等生产基础设施变更并要求人工批准
- 用 scan 复盘过往代理会话中被匹配的调用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L22: AgentTrail Guard is a free, open-source CLI
> L24: against 80 inspectable guardrails before it runs. Guard can block a
> L126: 1. **Your agent proposes a tool call.** Its hook sends Guard the tool name and inputs.

## 星数曲线

```mermaid
xychart-beta
    title "agenttrailhq/guard 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 13 --> 24
    line [14, 15, 18, 20, 21, 22, 23, 23]
```

2026-11-23 14 → 2026-12-22 23（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3eac00b4e9ae` · [字段定义](../../DATASET.md)*
