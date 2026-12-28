# Ratila1/JGuardrails

⭐ 17 · Java · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Ratila1/JGuardrails) · 个人维护

**为 Java LLM 应用加输入输出校验、PII 掩码与越狱检测**

面向 Java 开发者的 guardrails 库：以可组合的 rail 管道在 LLM 调用前后处理输入与输出，提供越狱/提示注入检测、PII 与密钥掩码、毒性检查、主题与长度过滤、JSON Schema 校验，每条 rail 输出 PASS/BLOCK/MODIFY 决策并可记录审计日志与指标。支持 Spring AI 与 LangChain4j 适配器，YAML 声明式策略，可选基于 Ollama 的本地 LLM 评审（默认关闭）。检测基于正则/关键词/校验和而非 ML 分类器，流式场景仅支持阻塞式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- rail 管道机制：PASS/BLOCK/MODIFY 三类决策，管道本身不调用 LLM
- PII 掩码支持 HMAC-SHA256 哈希与可选 TTL 有界可逆脱敏（PiiVault）
- Spring AI 1.x 与 LangChain4j 1.x 官方适配器，流式 fail-closed
- 内置 1,350 条良性负样本语料与 CI 强制的 FPR 回归门槛

## 适用场景

- 在 Java 后端服务中拦截越狱请求与不安全输出
- 发送给 LLM 前对用户输入中的邮箱/电话/卡号做 PII 掩码
- 为多租户 LLM 应用配置声明式策略与审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: JGuardrails is a framework-agnostic toolkit that adds programmable safety rails to any Java LLM application. Works 
> L71: The pipeline never calls the LLM itself. Your code calls the LLM — JGuardrails processes input and output around it
> L95: Spring Boot auto-configuration is available from `jguardrails-spring-ai`; LangChain4j 1.x wrappers are available fr

## 星数曲线

```mermaid
xychart-beta
    title "Ratila1/JGuardrails 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4c74c61cb63a` · [字段定义](../../DATASET.md)*
