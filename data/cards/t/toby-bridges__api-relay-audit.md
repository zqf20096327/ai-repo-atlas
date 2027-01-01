# toby-bridges/api-relay-audit

⭐ 949 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/toby-bridges/api-relay-audit) · [官网](https://apirelayaudit.com) · 个人维护 · 中文 README

**给 API 中转/代理用户的本地安全审计工具**

面向使用第三方 AI API 中转与 LLM 代理的用户，在本地对中转端点运行 14 步探针，检测隐藏提示注入、指令覆盖、上下文截断、工具调用改写、SSE 流异常、错误泄露及 Web3 钱包风险，生成带逐条证据和 LOW/MEDIUM/HIGH 分级的 Markdown/JSON 报告。分发为标准库加 curl 的零依赖独立脚本，另提供 MCP server、DeepSeek Harness 插件与 OpenClaw/Hermes Agent skill 形式。明确声明不认证中转安全、不替代人工审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 步本地探针覆盖提示注入、模型替换信号、上下文截断、错误泄露
- general/web3/full 三种运行档位，web3 档含转账指引、签名交易与私钥泄露检查
- 零依赖独立脚本 audit.py，API key 仅发送到用户指定中转 URL
- 提供 MCP server、DSH 插件与 Agent Skill 三种接入形态

## 适用场景

- 接入第三方 Claude/OpenAI 兼容中转前先本地审计其行为
- 检查代理是否注入提示、换模型或改写工具输出
- 在 agent 触碰钱包签名操作前审计中转的钱包风险
- 需要可复现的本地审计报告而非交出 API key 的网页工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L45: API Relay Audit is an independent, local security audit tool for AI API relays
> L46: and LLM proxies, informed by the paper. The current release checks observable
> L137: - `audit.py`: zero-dependency standalone script for quick local audits

## 星数曲线

```mermaid
xychart-beta
    title "toby-bridges/api-relay-audit 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 933 --> 950
    line [934, 938, 939, 940, 941, 942, 941, 942, 943, 944, 943, 944, 948, 949]
```

2026-12-02 934 → 2027-01-01 949（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `46040a141e83` · [字段定义](../../DATASET.md)*
