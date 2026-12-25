# ultramancode/spring-ai-privacy-guardrails

⭐ 26 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ultramancode/spring-ai-privacy-guardrails) · [官网](https://ultramancode.github.io/spring-ai-privacy-guardrails/) · 个人维护

**为 Spring AI 应用提供 PII 脱敏、工具授权与内容检查的护栏库**

面向 Spring AI 应用开发者的隐私与安全护栏库：在请求到达模型前对检测到的 PII 做 token 化，工具执行时按披露策略仅还原该工具所需的原始值，结果返回模型前再次保护；结合 Spring Security 按用户权限限制工具可见性与执行。内容检查支持规则、本地 ONNX 分类器或 HTTP guard 模型三种方式，PII 检测可用 Presidio 与 JVM 本地 OpenNLP。决策与调用可通过 Langfuse 记录，支持 MCP 集成。要求 Java 17+、Spring AI 2.0+、Spring Boot 4.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求级 PII token 化与按工具的最小披露策略
- 基于 Spring Security 的工具可见性与执行授权
- 规则、本地 ONNX 分类器或 HTTP guard 模型的内容检查
- Langfuse 记录模型调用、工具执行与护栏决策

## 适用场景

- LLM 应用中防止用户邮箱、客户 ID 等 PII 进入模型上下文
- 按用户角色限制模型可调用的工具
- 检查并拦截含攻击性或违规内容的输入与输出
- 在 RAG 或 MCP 工具链中落地隐私合规控制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **Apply privacy protection, tool authorization and content inspection to your application.**
> L11: Tokenize detected PII before it reaches the model. Reveal only the originals a tool needs, then protect its result 
> L42: |Limit tool visibility and execution using the current user's permissions|Tool Authorization|

## 星数曲线

```mermaid
xychart-beta
    title "ultramancode/spring-ai-privacy-guardrails 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-26 25 → 2026-12-25 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e34cabfd481a` · [字段定义](../../DATASET.md)*
