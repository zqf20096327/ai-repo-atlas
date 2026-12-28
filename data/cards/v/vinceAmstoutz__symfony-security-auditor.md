# vinceAmstoutz/symfony-security-auditor

⭐ 101 · PHP · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**Symfony 应用的多 Agent AI 安全审计 CLI，输出验证报告**

面向 Symfony 应用的安全审计工具：Attacker Agent 查找漏洞，Reviewer Agent 经最多三轮迭代剔除误报，输出经校验的报告，格式支持控制台、JSON、SARIF、HTML、Markdown。流水线为 Ingestion→Mapping→Audit→Report。与 PHPStan、Psalm、Dependabot 等静态与依赖扫描工具并行运行，目标覆盖业务逻辑、缺失授权、多文件攻击链等应用层缺陷。提供独立二进制（内置 PHP 运行时）与 Symfony bundle 两种安装方式，均需访问一个模型（API key、订阅 CLI 或本地模型）。支持 MCP 服务（实验性）、成本预估 dry-run、self-update 与 CI 集成。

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

- Attacker ⚔ Reviewer 对抗式多 Agent 循环，最多三轮迭代剔除误报
- 五种报告格式：console、JSON、SARIF、HTML、Markdown
- Provider 无关，经 symfony/ai 接入 API、订阅或本地模型
- --dry-run 扫描文件并估算 token 用量与成本，不调用 LLM

## 适用场景

- 在 CI 中夜间调度 Symfony 应用的应用层逻辑漏洞审计
- 以 SARIF 格式接入 GitHub Code Scanning 查看审计结果
- 通过 MCP 让 Claude Code、Cursor 等助手按需审计项目
- 全量审计前用 dry-run 估算 token 成本

## 场景标签

`多智能体` `网络安全` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L21: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o
> L64: Nothing but the binary and access to a model: an API key, a Claude or ChatGPT subscription through its CLI, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-10", "2026-12-28"]
    y-axis "stars" 100 --> 103
    line [101, 102, 101, 101]
```

2026-11-29 101 → 2026-12-28 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f38f199cce80` · [字段定义](../../DATASET.md)*
