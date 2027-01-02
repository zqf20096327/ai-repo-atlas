# crp4222/PrivAiTe

⭐ 96 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/crp4222/PrivAiTe) · [官网](https://crp4222.github.io/PrivAiTe/) · 个人维护

**本地 PII 脱敏代理：在请求离开机器前抹除密钥与个人数据**

自托管代理，运行在 OpenAI 兼容客户端与 LLM 提供商之间：解析请求 JSON 中的消息文本、工具结果与工具调用参数，将姓名、邮箱、卡号、密钥替换为占位符，收到回复后还原（含流式输出）；检测失败时阻断请求而非转发。检测在本地运行（Presidio + 开源 Privacy Filter 模型），可选自训练 MiniLM 模型预设，含 Apple Neural Engine 加速选项。限制：检测为统计性 best-effort，不做匿名化只做假名化，不扫描 agent 自身的 system/instructions 字段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析并脱敏工具调用参数中的值，回复含流式可还原
- 网关模式代理 Claude Code / Codex 的原生协议
- 自带检测模型 privaite-pii-minilm，可选 ultrafast/minilm 预设
- 自定义 regex 模式、allow_list、按类型处置与 block_entities

## 适用场景

- 让编码 agent 读取本地 .env、日志时密钥不出机器
- 企业向云端 LLM 发送含个人数据的文本时做传输最小化
- 为 Open WebUI 等自托管前端前置脱敏层

## 场景标签

`模型网关` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Your coding agent reads your `.env` files, logs and command output, and everything it reads goes to the LLM provid
> L55: **Connect:** point any OpenAI-compatible client at `http://localhost:8400/v1` with the key `change-me` (from Open W
> L59: Gateway mode (opt-in, off by default) speaks the native protocols of agent CLIs. It scrubs each request, tool resul

## 星数曲线

```mermaid
xychart-beta
    title "crp4222/PrivAiTe 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 72 --> 98
    line [74, 75, 76, 77, 80, 82, 83, 85, 86, 87, 88, 89, 93, 96, 96]
```

2026-12-04 74 → 2027-01-02 96（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `683bc343b5db` · [字段定义](../../DATASET.md)*
