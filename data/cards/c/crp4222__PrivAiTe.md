# crp4222/PrivAiTe

⭐ 75 · Python · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/crp4222/PrivAiTe) · [官网](https://crp4222.github.io/PrivAiTe/) · 个人维护

**本地 PII 脱敏代理：让 LLM 请求不出机器**

自托管的本地代理，在请求离开本机前替换其中的姓名、邮箱、密钥与卡号等个人数据，回复返回后流式还原占位符，覆盖消息文本、工具调用参数与工具结果。检测在本地运行（Presidio 与隐私过滤模型），失败即拦截，无遥测。可选网关模式以原生协议接入 Claude Code / Codex 等代理 CLI，自带 detection model 提供 opt-in 预设。README 明确威胁模型：保护出口而非 agent 本身，检测是尽力而为的统计行为，定位为假名化而非匿名化。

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

- 解析 JSON 内部：工具调用参数逐值扫描，回复流式还原
- 网关模式接入 Claude Code / Codex 原生协议，含检测缓存
- 自带 pii-minilm 检测模型，ultrafast 预设跑 Apple Neural Engine（17 ms/文档）
- 自带基准：3 个未参与训练的语料、25 个系统的对比数据

## 适用场景

- 让 Claude Code / Codex 等 agent CLI 使用云端模型时不外泄本地密钥与个人信息
- 为 OpenAI 兼容应用加一层本地脱敏代理
- GDPR/HIPAA 场景下的传输最小化措施（仍需自行承担数据控制者责任）

## 场景标签

 · 领域:LLM 基础设施/隐私与安全

## 证据(README 行号)

> L3: **Your coding agent reads your `.env` files, logs and command output, and everything it reads goes to the LLM provid
> L59: Gateway mode (opt-in, off by default) speaks the native protocols of agent CLIs. It scrubs each request, tool resul

## 星数曲线

```mermaid
xychart-beta
    title "crp4222/PrivAiTe 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 52 --> 77
    line [54, 63, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-07 54 → 2026-12-07 75（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `64a8f800353a` · [字段定义](../../DATASET.md)*
