# AgnostAI/agnost-pii

⭐ 5 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AgnostAI/agnost-pii) · [官网](https://pii.agnost.ai) · 组织维护

**32M 参数 PII 脱敏模型：清洗 AI agent 与 OTel 链路数据**

面向 AI-agent 与 OpenTelemetry 链路的 PII 脱敏库：内置 32M 参数模型，在 CPU 上本地运行，对 tool-call 参数、SQL 结果、堆栈、.env 转储和对话转录中的姓名、邮箱、电话、地址、ID 与密钥做掩码处理。提供 Python 与 TypeScript 双端实现（同一模型、输出一致）、OTel span processor（后台线程脱敏、fail-closed、溢出策略）、可逆假名化（加密保险库）与离线/内网部署支持。默认英文优先，仅脱敏出生日期等特定日期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32M 参数本地模型，CPU 运行，模型约 130 MB 从 Hugging Face 下载并缓存
- OTel span processor 后台脱敏，fail-closed 与队列溢出策略（mask/drop）
- 可逆假名化：同一真实值映射同一假值，加密保险库可恢复并支持密钥轮换
- Python 与 TypeScript 输出一致，支持 ONNX int8（51 MB）与离线安装

## 适用场景

- 在追踪后端接收前清洗 agent 链路中的用户敏感信息
- 对 OpenAI/Anthropic 风格 tool-call 参数做结构保持的 JSON 脱敏
- 内网/隔离环境下部署本地 PII 脱敏管道
- 需要可恢复脱敏（授权用户还原原值）的合规场景

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A 32M-parameter PII redactor for AI-agent and OpenTelemetry traces. It removes
> L34: masked, spans = r.redact("Email john.smith@example.com or call 555-0100.")
> L78: Wrap your exporter's processor. Spans are queued and redacted on a background

## 星数曲线

```mermaid
xychart-beta
    title "AgnostAI/agnost-pii 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-17 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `41594e8b556f` · [字段定义](../../DATASET.md)*
