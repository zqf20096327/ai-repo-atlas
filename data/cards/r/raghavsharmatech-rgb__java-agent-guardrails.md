# raghavsharmatech-rgb/java-agent-guardrails

⭐ 8 · Java · MIT · 推送 2026-12-14 · [GitHub](https://github.com/raghavsharmatech-rgb/java-agent-guardrails) · [官网](https://raghavsharmatech-rgb.github.io/guide.html) · 个人维护

**把后端工程模式映射到 LLM agent 的零依赖 Java 参考库**

以 Java 21 编写的参考实现，将 12 种后端工程模式一一映射为对应的 agent 版本类：熔断→模型降级、重试→指数退避、限流→token 预算、DTO 校验→带修复回路的结构化输出、幂等端点→幂等工具调用、基于角色的访问→按 agent 的工具权限、maker-checker→人工审批、MDC→agent trace、特性开关→可回滚的 prompt 版本、单元测试→golden set 评测。`GuardedToolRunner` 把权限检查、审批、幂等执行与 trace 串成一条状态变更路径。面向从后端转向 AI 开发的工程师，仅依赖 JDK，无 API key，用 fake model 演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个模式类逐一映射后端模式到 agent 场景
- 幂等键由 harness 而非模型生成，防重复写入
- 结构化输出校验失败回喂模型的修复回路
- 23 个测试与可接入 CI 的 golden set 评测（EvalSuite）

## 适用场景

- 为生产环境的 agent 加上降级、预算与幂等保护
- 给不可逆操作接入人工审批流程
- 在 CI 中用通过率阈值门控 agent 评测

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: This repo turns that idea into working code. Each class is one backend pattern mapped to its agent version:
> L27: `GuardedToolRunner` ties the tool-side pieces into one path: **permission check → approval gate → idempotent execut
> L65: - implement `LlmClient` with Spring AI, LangChain4j or the provider SDK

## 星数曲线

```mermaid
xychart-beta
    title "raghavsharmatech-rgb/java-agent-guardrails 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-18 7 → 2026-12-23 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a1388867ab3c` · [字段定义](../../DATASET.md)*
