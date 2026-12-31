# Lelu-ai/lelu

⭐ 118 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 工具调用提供策略拦截、人工审批与审计的安全层**

Lelu 在 agent 执行动作前进行策略检查：以 hook 形式接入 Claude Code 与 Codex CLI，拦截危险 shell 命令、受保护文件读写、密钥读取和外发数据；也提供独立引擎，供自建 agent 与 MCP server 以 HTTP 调用获取 allow/deny/human_review/compute 四种决策，并产出哈希链签名的审计日志。人工审批绑定单次精确调用，支持 Slack/Teams/PagerDuty。本地运行，无账号；hook 无法看见脚本内部，README 自述其非沙箱。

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

- hook 形式接入 Claude Code/Codex，含 shadow 模式渐进启用
- 独立引擎输出 allow/deny/human_review/compute 四种决策
- 策略支持 YAML、OPA/Rego、Cedar 与 CEL 参数条件
- 哈希链审计日志可验证、重放并导出 SIEM

## 适用场景

- 阻止编码 agent 执行 rm -rf 主目录等危险命令
- agent 读取密钥后的数据外发转人工审批
- 为自建 agent 加授权与审计层
- 团队通过 Slack/PagerDuty 审批高危工具调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  Lelu blocks Claude Code and Codex from deleting your home folder, and stops for you on force-pushes,
> L82: |Rules|Built in, plus your own in a JSON file|YAML, OPA/Rego, Cedar, and conditions on arguments|
> L93: It's one HTTP call from any language or framework. Lelu sits next to your policy engine and identity provider, not 

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 85 --> 121
    line [88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113, 115, 116, 117, 118]
```

2026-12-02 88 → 2026-12-31 118（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4900a63cc8c9` · [字段定义](../../DATASET.md)*
