# Latet-AI/latet

⭐ 18 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/Latet-AI/latet) · [官网](https://latet.ai) · 组织维护

**给 AI Agent 用的本地隐私防火墙：出站脱敏、回填真实值**

Latet 作为代理运行在 AI Agent 与云端模型之间：请求离开本机前，将密钥、个人信息替换为同形状的确定性假值，响应返回后在本地还原真实值。检测覆盖密钥、邮箱、IBAN、证件号等，另提供可选本地审查模型（llama.cpp/Ollama/LM Studio）识别无固定格式的敏感文本，以及人工审批的 Live Reviewer。支持 Claude Code、Codex、Gemini CLI、OpenCode 及 OpenAI 兼容 Agent；全部本地运行，无遥测。企业版增加锁定规则、单点登录与审计报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同形状确定性假值替换，本地还原真实值
- 可选本地审查模型识别散文中的敏感信息
- 支持 Claude Code/Codex/Gemini CLI/OpenCode 及 OpenAI 兼容 Agent
- 本地仪表盘展示每条请求的发送与脱敏详情

## 适用场景

- 让 Agent 处理含客户数据或凭证的代码而不泄露真实值
- 团队在服务器部署统一为 CI 与多个 Agent 脱敏
- 通过仪表盘审计 Agent 实际外发了什么

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5: Latet stands between your AI agent and the cloud model. Before a request leaves your machine, it
> L91:  any agent that takes an OpenAI-compatible base URL. At work, Latet goes in front of your company's
> L97: - **Nothing goes to a Latet cloud.** Everything runs on your machine: there is no Latet cloud

## 星数曲线

```mermaid
xychart-beta
    title "Latet-AI/latet 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-12", "2026-12-25", "2026-12-30"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-01 15 → 2026-12-30 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cf46728d7b42` · [字段定义](../../DATASET.md)*
