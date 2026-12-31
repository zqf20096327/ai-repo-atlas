# anshug/claude-mythos

⭐ 62 · CC-BY-4.0 · 推送 2026-12-26 · [GitHub](https://github.com/anshug/claude-mythos) · [官网](https://www.tejascybernetwork.com/) · 个人维护

**将 LLM 变成协同红队的提示词框架，用于漏洞发现**

Claude Mythos 是一组提示词加方法论，将 LLM 组织为多智能体攻击性安全系统。内置七类专职 agent：Recon 攻击面映射、Hunter 漏洞发现、Adversarial 漏洞链组合、Exploit PoC 验证、Triage 按 CVSS 评分、AI Security 检测 LLM 特有风险、Secrets & Supply Chain 检查凭据与依赖风险。使用方式为复制主提示词到 Claude/ChatGPT 或本地 LLM，提供目标代码库后运行分析，输出按 Confirmed/Plausible/Theoretical 三级验证分级。仅限授权测试与隔离环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个专职 agent 覆盖侦察、漏洞挖掘、漏洞链、PoC 验证、评分、AI 安全与供应链
- 三级验证模型：Confirmed（运行时利用）/Plausible/Theoretical
- 覆盖 prompt injection、RAG 上下文投毒、工具滥用等 LLM 攻击面检测
- CC BY 4.0 许可，允许商用并要求署名

## 适用场景

- 红队演练与攻击性安全测试
- 应用安全评审中补充漏洞发现
- 测试 AI agent 应用的安全风险
- 漏洞赏金项目的信息收集与验证辅助

## 场景标签

`多智能体` `网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > Turn LLMs into **multi-agent offensive security systems** capable of discovering real, exploitable vulnerabilities
> L11: **Claude Mythos Red Teaming Framework** is a production-grade prompt + methodology that transforms LLMs into a **co
> L39: RECON → HUNTER → ADVERSARIAL → EXPLOIT → TRIAGE → AI SECURITY → SECRETS & SUPPLY CHAIN

## 星数曲线

```mermaid
xychart-beta
    title "anshug/claude-mythos 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-12-25 61 → 2026-12-31 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cf799b18c682` · [字段定义](../../DATASET.md)*
