# crp4222/PrivAiTe

⭐ 96 · Python · BSD-3-Clause · 推送 2026-12-22 · [GitHub](https://github.com/crp4222/PrivAiTe) · [官网](https://crp4222.github.io/PrivAiTe/) · 个人维护

**本地脱敏代理：在请求发往 LLM 前清除 PII 与密钥**

自托管的本地代理，拦截发往 LLM 提供商及 agent CLI 的请求，对消息文本、工具调用参数、工具结果中的姓名、邮箱、卡号、密钥做替换，并在回复中还原占位符（含流式输出）。检测由 Presidio、OpenAI Privacy Filter 及自研 MiniLM 模型（opt-in 预设）在本机完成，无遥测，检测失败时阻断请求而非转发。提供网关模式对接 Claude Code 与 Codex（后者为 beta）。README 明确威胁模型边界：保护出口而非 agent 本身，system/instructions 字段不扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析并逐值清洗 JSON 内的工具调用参数与工具结果
- 回复还原含流式输出；检测失败时请求被阻断（fail closed）
- 自研检测模型 crp4222/privaite-pii-minilm，ultrafast 预设在 Apple Neural Engine 上运行
- 自带 verify 演示：一条命令对比直连与经代理的泄漏差异，无需 API key

## 适用场景

- 让 Claude Code / Codex 等 agent CLI 在发送请求前隐藏本机密钥与个人数据
- 为 OpenAI 兼容应用（如 Open WebUI）统一加一层出口脱敏
- GDPR 场景下对发往云提供商的内容做假名化与传输最小化

## 场景标签

 · 领域:LLM 基础设施/隐私安全

## 证据(README 行号)

> L3: **Your coding agent reads your `.env` files, logs and command output, and everything it reads goes to the LLM provid
> L55: **Connect:** point any OpenAI-compatible client at `http://localhost:8400/v1` with the key `change-me` (from Open W
> L59: Gateway mode (opt-in, off by default) speaks the native protocols of agent CLIs. It scrubs each request, tool resul

## 星数曲线

```mermaid
xychart-beta
    title "crp4222/PrivAiTe 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 71 --> 98
    line [73, 74, 75, 76, 77, 80, 82, 83, 85, 86, 87, 88, 89, 93, 96, 96]
```

2026-12-03 73 → 2027-01-01 96（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7fd35a2c963e` · [字段定义](../../DATASET.md)*
