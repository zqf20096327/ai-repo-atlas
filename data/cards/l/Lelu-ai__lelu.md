# Lelu-ai/lelu

⭐ 113 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 的 MCP 工具调用提供策略拦截、人工审批与审计**

Lelu 是一个本地运行的开源 agent 安全工具，由两部分组成：hook 部分通过 setup 命令接入 Claude Code 和 Codex CLI，对 shell 命令、文件路径与网络请求做检查，支持拦截 rm -rf、强制推送、密钥读取及敏感数据外发等动作；engine 部分供开发者自建 agent 接入，输出 allow/deny/human_review/compute 四种决策，策略支持 YAML、OPA/Rego、Cedar 与 CEL 条件，审批绑定到单次精确调用，审计日志可验证、重放并导出至 SIEM。默认以 shadow 模式运行，仅记录不拦截。技术栈为 Go 引擎、Next.js 仪表盘、SQLite/Postgres。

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

- hook 与 engine 两种形态，可单独使用；策略支持 YAML、OPA/Rego、Cedar 与 CEL 条件
- 审批绑定到单次精确调用，支持多审批人 quorum 与 Slack/Teams/PagerDuty 通知
- 审计日志可验证、按新策略重放、导出证据并流向 SIEM
- 默认 shadow 模式仅记录，确认后再开启拦截

## 适用场景

- 给 Claude Code / Codex 加一道本地安全网，拦截危险命令和密钥外发
- 为自建 agent 的工作流接入人工审批与审计
- 团队通过共享仪表盘和 Slack 审批管理 agent 行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L79: |Checks|Shell commands, file paths, web fetches|Any action you send it, against your policy|
> L84: **With the engine, an approval covers one exact call, once**, unless the reviewer chooses to grant more (docs/APPRO
> L91: It's one HTTP call from any language or framework. Lelu sits next to your policy engine and identity provider, not 

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 116
    line [82, 85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113]
```

2026-11-27 82 → 2026-12-26 113（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `23332d000f3f` · [字段定义](../../DATASET.md)*
