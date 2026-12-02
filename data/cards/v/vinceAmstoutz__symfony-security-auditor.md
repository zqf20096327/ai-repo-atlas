# vinceAmstoutz/symfony-security-auditor

⭐ 102 · PHP · MIT · 推送 2026-11-30 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**给 Symfony 应用做多 Agent AI 安全审计的 CLI/Bundle 工具**

面向 Symfony 应用的安全审计工具：由 Attacker 与 Reviewer 两个对抗性 agent 组成流水线（Ingestion → Mapping → Audit → Report），最多三轮迭代剔除误报，输出 console/JSON/SARIF/HTML/Markdown 报告。通过 symfony/ai 实现供应商无关接入，支持 API key、Claude/ChatGPT 订阅 CLI 或 Ollama 本地模型。提供两种运行方式：自带 PHP 运行时的独立原生二进制（免装 PHP/Composer），或经 Flex 接入的 Symfony bundle（需 PHP 8.3+ 与 Symfony 7.4+）。附带 --dry-run 成本估算、doctor 自检与实验性 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Attacker ⚔ Reviewer 对抗循环，最多三轮剔除误报后输出验证报告
- 独立二进制自带 PHP 运行时，审计零侵入目标项目
- 供应商无关：API key、订阅 CLI、Ollama 本地模型均可
- --dry-run 在不调用 LLM 的情况下估算 token 与成本

## 适用场景

- 在 CI 中夜间调度审计 Symfony 项目的应用层逻辑漏洞
- 以 SARIF 格式接入 GitHub Code Scanning 做协作受限的报告
- 通过 MCP 让 Claude Code/Cursor 等 AI 助手按需审计项目
- 全量审计前先用 dry-run 估算审计成本

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L21: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o
> L64: Nothing but the binary and access to a model: an API key, a Claude or ChatGPT subscription through its CLI, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-02"]
    y-axis "stars" 98 --> 103
    line [100, 99, 101, 102, 102]
```

2026-10-30 100 → 2026-12-02 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `66ff4c0933f8` · [字段定义](../../DATASET.md)*
