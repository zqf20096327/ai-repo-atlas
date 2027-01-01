# Lelu-ai/lelu

⭐ 119 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 的 MCP 工具调用加策略、人工审批与审计**

Lelu 是一个开源的 agent 工具调用防护层：以 hook 形式接入 Claude Code/Codex，拦截并按策略判定 shell 命令、文件路径与 web fetch；另提供独立引擎，对自建 agent 的任意动作做授权判定（allow/deny/human_review/compute），策略支持 YAML、OPA/Rego、Cedar 与 CEL 条件，审批绑定单次调用，审计日志带签名哈希链并可导出/流送 SIEM。npm 安装，本地运行，MIT 许可，另有托管版。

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

- hook + 引擎两部分可单独使用，hook 内置规则加自定义 JSON 规则
- 引擎支持 YAML/OPA-Rego/Cedar/CEL 策略与签名哈希链审计日志
- 人工审批绑定单次精确调用，支持多人法定人数与升级
- 默认 shadow 模式仅记录不拦截，本机运行无需账号

## 适用场景

- 阻止 coding agent 执行 rm -rf、读取密钥或外发敏感数据
- 自建 agent 的关键动作接入人工审批与可验证审计
- 安全团队对并行 agent 做统一策略与 SIEM 取证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L105: It's one HTTP call from any language or framework. Lelu sits next to your policy engine and identity provider, not
> L169: - **Policy**: YAML roles and rules, OPA/Rego, Cedar (docs/CEDAR.md), CEL `when:` conditions on arguments

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 86 --> 122
    line [89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113, 115, 116, 117, 118, 119]
```

2026-12-03 89 → 2027-01-01 119（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `befe3ad05490` · [字段定义](../../DATASET.md)*
