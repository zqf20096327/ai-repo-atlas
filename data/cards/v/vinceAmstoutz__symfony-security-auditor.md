# vinceAmstoutz/symfony-security-auditor

⭐ 101 · PHP · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vinceAmstoutz/symfony-security-auditor) · 个人维护

**面向 Symfony 应用的多 Agent AI 安全审计工具**

针对 Symfony 应用运行对抗式多 Agent 审计：Attacker agent 寻找漏洞，Reviewer agent 经最多三轮迭代剔除误报，输出经校验的报告，支持 console/JSON/SARIF/HTML/Markdown 五种格式。流水线为摄取→映射→审计→报告。提供独立原生二进制（自带 PHP 运行时）与 Symfony Flex bundle 两种安装方式，均可通过实验性 MCP 服务器供 AI 客户端调用；支持 --dry-run 估算 token 与成本，模型接入经 symfony/ai 实现 provider 无关。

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

- Attacker ⚔ Reviewer 对抗循环（最多三轮）剔除误报
- provider 无关：API key、Claude/ChatGPT 订阅 CLI 或本地模型（如 Ollama）
- 五种报告格式输出，SARIF 可接入 GitHub Code Scanning
- --dry-run 无 LLM 调用即可估算 token 用量与成本

## 适用场景

- Symfony 项目上线前做应用级逻辑漏洞审计
- CI 夜间任务定期扫描并输出 SARIF 到 GitHub Code Scanning
- 让 Claude Code/Cursor 等 MCP 客户端按需调用审计

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-powered, multi-agent security auditor for Symfony applications. An adversarial **Attacker ⚔ Reviewer** loop catch
> L21: An adversarial **Attacker** agent hunts for vulnerabilities; a skeptical **Reviewer** agent culls false positives o

## 星数曲线

```mermaid
xychart-beta
    title "vinceAmstoutz/symfony-security-auditor 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-12-04 102 → 2027-01-02 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `30c67b6d98c3` · [字段定义](../../DATASET.md)*
