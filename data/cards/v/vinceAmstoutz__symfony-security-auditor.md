# vinceAmstoutz/symfony-security-auditor

⭐ 101 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**面向 Symfony 应用的多 Agent AI 安全审计工具**

基于 symfony/ai 的 Symfony 应用安全审计器：一个攻击型 Agent 寻找漏洞，另一个审查型 Agent 在最多三轮迭代中剔除误报，最终输出经校验的报告，格式覆盖 console/JSON/SARIF/HTML/Markdown。提供两种安装方式：自带 PHP 运行时的独立二进制（Linux/macOS/Windows）与通过 Flex 接入的 Symfony bundle（需 PHP 8.3+、Symfony 7.4+）。支持 --dry-run 估算 token 与成本、MCP 服务器（实验性）供 AI 助手调用、夜间 CI 调度。定位为与 PHPStan/Dependabot 等工具互补，针对应用层逻辑漏洞。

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

- Attacker ⚔ Reviewer 对抗式多 Agent 审计循环，最多三轮迭代剔除误报
- 通过 symfony/ai 实现 provider 无关：API key、Claude/ChatGPT 订阅 CLI 或本地模型
- 独立二进制自带 PHP 运行时，无需 PHP/Composer 环境
- --dry-run 无 LLM 调用即可估算 token 用量与成本

## 适用场景

- 对 Symfony 项目做应用层逻辑漏洞的 CI 安全审计
- 在完整审计前用 dry-run 估算 API 成本
- 通过 MCP 让 Claude Code/Cursor 等 AI 助手按需审计项目
- 夜间 CI 定期扫描并输出 SARIF 到 GitHub Code Scanning

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L21: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o
> L64: Nothing but the binary and access to a model: an API key, a Claude or ChatGPT subscription through its CLI, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-10", "2026-12-25"]
    y-axis "stars" 100 --> 103
    line [101, 102, 101, 101]
```

2026-11-26 101 → 2026-12-25 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b3e5c9f6b195` · [字段定义](../../DATASET.md)*
