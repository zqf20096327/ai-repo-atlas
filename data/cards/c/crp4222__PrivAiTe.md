# crp4222/PrivAiTe

⭐ 74 · Python · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/crp4222/PrivAiTe) · [官网](https://crp4222.github.io/PrivAiTe/) · 个人维护

**本地 PII 脱敏代理：请求出机前清除个人数据与密钥**

自托管的本地代理，拦截发往 LLM API 与 agent CLI 的请求，对消息文本、工具调用参数与工具结果做本地检测并替换姓名、邮箱、卡号、密钥等实体，响应返回时还原占位符（含流式）。默认用 Presidio 与开源 Privacy Filter 模型，另提供自训练 MiniLM 检测模型的可选预设。检测失败时阻断请求而非转发，无遥测。通过 Docker 或 pip 运行，任何 OpenAI 兼容客户端可接入；网关模式（默认关闭）支持 Claude Code 与 Codex 的原生协议。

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

- 解析并逐值清洗工具调用 JSON 参数，响应含流式还原占位符
- 自训练检测模型提供 ultrafast（Apple Neural Engine）与 minilm（CPU）可选预设
- 网关模式支持 Claude Code 与 Codex 原生协议，含检测缓存
- 自定义 regex 类型、allow_list、block_entities 与按类型处置策略

## 适用场景

- 让 Claude Code/Codex 等编码 agent 读取本地文件时不泄露密钥与个人信息
- 企业内为 OpenAI 兼容应用加一层出站数据最小化
- 面向 GDPR 场景的伪名化传输前处理

## 场景标签

 · 领域:LLM 基础设施/安全隐私

## 证据(README 行号)

> L3: **Your coding agent reads your `.env` files, logs and command output, and everything it reads goes to the LLM provid
> L59: Gateway mode (opt-in, off by default) speaks the native protocols of agent CLIs. It scrubs each request, tool resul
> L78: - **It fails closed and stays local.** If detection errors, the request is blocked, not forwarded. Detection (Presi

## 星数曲线

```mermaid
xychart-beta
    title "crp4222/PrivAiTe 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 52 --> 76
    line [58, 54, 63, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-02 58 → 2026-12-05 74（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b9a67ad223da` · [字段定义](../../DATASET.md)*
