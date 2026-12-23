# ultramancode/spring-ai-privacy-guardrails

⭐ 26 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ultramancode/spring-ai-privacy-guardrails) · [官网](https://ultramancode.github.io/spring-ai-privacy-guardrails/) · 个人维护

**为 Spring AI 应用提供 PII 脱敏、工具鉴权与内容检查的防护库**

以 Spring Boot Starter 形式发布的防护层：在请求到达模型前对检测到的 PII 做令牌化，通过按工具的披露策略仅向指定工具还原原始值，并对结果再次保护；结合 Spring Security 实现按用户角色的工具可见性与执行控制；内容检查支持规则预设、本地 ONNX 分类器或 HTTP guard 模型；决策记录可写入 Langfuse。要求 Java 17+、Spring AI 2.0.0+、Spring Boot 4.0.0+、Spring Security 7.0.0+，通过 Gradle/Maven 引入 starter 使用。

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

- 请求级 PII 令牌化与按工具最小披露策略
- 基于 Spring Security 的工具可见性与执行鉴权（如仅 ADMIN 可执行）
- 内容检查支持规则预设、本地 ONNX 分类器与 HTTP guard 模型三种方式
- PII 检测可选 Presidio 与 JVM 本地 OpenNLP

## 适用场景

- 让 Spring AI 应用在发给模型前对用户邮箱、客户 ID 等 PII 脱敏
- 按登录用户角色限制 LLM 可调用的工具
- 在模型输入输出侧拦截违规内容并留存审计轨迹

## 场景标签

 · 领域:LLM 基础设施/安全与隐私防护

## 证据(README 行号)

> L9: **Apply privacy protection, tool authorization and content inspection to your application.**
> L62: Use Java 17 or later, Spring AI 2.0.0 or later and Spring Boot 4.0.0 or later.
> L115: This customer lookup example combines privacy protection, Spring Security tool authorization and content inspectio

## 星数曲线

```mermaid
xychart-beta
    title "ultramancode/spring-ai-privacy-guardrails 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-05", "2026-12-23"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-24 24 → 2026-12-23 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3071e9c8aee1` · [字段定义](../../DATASET.md)*
