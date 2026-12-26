# anshug/claude-mythos

⭐ 62 · CC-BY-4.0 · 推送 2026-12-24 · [GitHub](https://github.com/anshug/claude-mythos) · [官网](https://www.tejascybernetwork.com/) · 个人维护

**把 LLM 变成协调红队的安全提示词框架**

由提示词与方法论构成的安全测试框架：六个专职 agent（侦察、漏洞猎取、对抗链、漏洞利用验证、分级、AI 安全）按 RECON→HUNTER→ADVERSARIAL→EXPLOIT→TRIAGE→AI SECURITY 流程协作，覆盖注入、鉴权绕过、逻辑缺陷、提示注入等发现目标，并生成 PoC 做运行时验证与三级（Confirmed/Plausible/Theoretical）评级。使用方式为复制提示词到 Claude/ChatGPT/本地 LLM 并提供目标代码库，无独立安装。仅限授权环境使用。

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

- 六 agent 流水线：侦察→漏洞猎取→对抗链→利用验证→分级→AI 安全
- PoC 运行时验证与三级评级，高/严重问题需 Tier 1/2
- 覆盖 LLM 专属风险：提示注入、RAG 上下文投毒、工具滥用
- 附 CVSS 分级与供应链/凭据检测能力

## 适用场景

- 红队与渗透测试中辅助发现可利用漏洞
- AppSec 评审与创业公司安全就绪检查
- AI agent 与 LLM 应用的安全测试
- 赏金漏洞挖掘的辅助分析

## 场景标签

`多智能体` `提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Claude Mythos Red Teaming Framework** is a production-grade prompt + methodology that transforms LLMs into a **co
> L39: RECON → HUNTER → ADVERSARIAL → EXPLOIT → TRIAGE → AI SECURITY
> L106: Paste it into:

## 星数曲线

```mermaid
xychart-beta
    title "anshug/claude-mythos 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 60 --> 63
    line [61, 62]
```

2026-12-25 61 → 2026-12-26 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `755410b6bc7b` · [字段定义](../../DATASET.md)*
