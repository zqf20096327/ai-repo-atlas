# vinceAmstoutz/symfony-security-auditor

⭐ 101 · PHP · MIT · 推送 2026-11-27 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**用多智能体 LLM 审计 Symfony 应用的安全漏洞**

面向 Symfony 应用的多智能体安全审计工具：Attacker 智能体寻找漏洞，Reviewer 智能体在最多三轮迭代中剔除误报，输出经校验的报告（console/JSON/SARIF/HTML/Markdown）。定位为与 PHPStan、SAST、依赖扫描器并行运行，针对应用层逻辑缺陷。提供两种运行方式：自带 PHP 运行时的独立二进制，以及通过 Flex 接入的 Symfony bundle（需 PHP 8.3+ 与 Symfony 7.4+）。通过 symfony/ai 与模型提供方对接，支持 --dry-run 估算成本，可经 MCP（实验性）暴露给 AI 助手。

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

- Attacker ⚔ Reviewer 对抗式多智能体审计循环（最多三轮迭代）
- 独立二进制自带 PHP 运行时，支持 Linux/macOS/Windows，SHA-256 校验安装
- 报告输出 console/JSON/SARIF/HTML/Markdown，敏感凭据（secrets-vault、Authorization 头等）在代码离开本机前脱敏
- --dry-run 无 LLM 调用估算 token 与成本；支持 MCP 暴露（实验性）

## 适用场景

- 在 CI 中对 Symfony 项目做夜间安全审计并输出 SARIF 到 GitHub Code Scanning
- 审计前用 --dry-run 估算 LLM 成本
- 查找 SAST 与依赖扫描器覆盖不到的应用层授权/业务逻辑漏洞

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L32: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o
> L161: Installing the bundle requires **PHP 8.3+ and Symfony 7.4+** in the host application (see `composer.json`) — the s

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 98 --> 102
    line [99, 100, 99, 101, 101]
```

2026-10-26 99 → 2026-11-28 101（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9bf1d6d99e3d` · [字段定义](../../DATASET.md)*
