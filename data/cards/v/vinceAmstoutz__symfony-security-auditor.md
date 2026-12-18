# vinceAmstoutz/symfony-security-auditor

⭐ 101 · PHP · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**为 Symfony 应用做多 Agent AI 安全审计的 CLI/Bundle 工具**

面向 Symfony 应用的多 Agent 安全审计工具：Attacker Agent 寻找漏洞，Reviewer Agent 在至多三轮迭代中剔除误报，最终输出经验证的报告，支持 console/JSON/SARIF/HTML/Markdown 格式。定位为对 PHPStan、Psalm、Dependabot 等静态分析与依赖扫描工具的补充，针对应用层逻辑缺陷。提供独立二进制（自带 PHP 运行时）与 Symfony Bundle 两种安装方式，可经 MCP 服务给 AI 助手调用，并支持 --dry-run 预估 token 成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Attacker ⚔ Reviewer 对抗式多 Agent 审计循环（至多三轮迭代）
- 报告输出 console/JSON/SARIF/HTML/Markdown，可对接 GitHub Code Scanning
- Provider-agnostic：支持 API key、Claude/ChatGPT 订阅 CLI、Ollama 本地模型
- --dry-run 在不调用 LLM 的情况下预估 token 用量与成本

## 适用场景

- 作为夜间 CI 任务审计 Symfony 项目的应用层逻辑漏洞
- 以 SARIF 格式把审计结果接入 GitHub Code Scanning
- 让 Claude Code/Cursor 等 AI 助手通过 MCP 发起项目审计
- 全量审计前用 --dry-run 预估 API 成本

## 场景标签

`多智能体` `网络安全` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L21: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o
> L23: 🔀 **Pipeline**: Ingestion → Mapping → Audit (Attacker ⚔ Reviewer) → Report.

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-30", "2026-12-10", "2026-12-18"]
    y-axis "stars" 100 --> 103
    line [101, 102, 101, 101]
```

2026-11-19 101 → 2026-12-18 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `679605e35dd6` · [字段定义](../../DATASET.md)*
