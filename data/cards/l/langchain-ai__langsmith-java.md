# langchain-ai/langsmith-java

⭐ 34 · Kotlin · MIT · 推送 2026-12-09 · [GitHub](https://github.com/langchain-ai/langsmith-java) · 组织维护

**LangSmith REST API 的 Java SDK，供 Java 应用接入**

面向 Java 开发者的 LangSmith REST API 客户端库，发布于 Maven Central。提供同步与异步客户端、自动分页、文件上传、原始响应访问与按 HTTP 状态码分类的异常体系；客户端经环境变量或系统属性配置，内置指数退避重试（默认 2 次）与 90 秒默认超时，兼容 ProGuard/R8。运行要求 Java 8 及以上，依赖 Jackson 2.13.4+ 做 JSON 序列化，当前版本为 0.1.0-beta.30。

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

- 同步/异步双客户端，支持自动分页（autoPager）
- 按 HTTP 状态码映射的类型化异常与自动重试机制
- 环境变量/系统属性配置，支持 ProGuard 与 R8 keep 规则
- 通过 SandboxClient 为 run 与 OpenTelemetry span 写入 sandbox_id 元数据

## 适用场景

- 在 Java 服务中查询与上报 LangSmith 的运行记录
- 将 Java 应用的 LLM 调用追踪接入 LangSmith 平台
- 为 LangSmith 数据集批量上传示例数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: The LangSmith Java SDK provides convenient access to the LangSmith REST API from applications written in Java.
> L32: This library requires Java 8 or later.

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-java 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-11 34 → 2026-12-10 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0ea60c7835ea` · [字段定义](../../DATASET.md)*
