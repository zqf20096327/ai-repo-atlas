# langchain-ai/langsmith-java

⭐ 35 · Kotlin · MIT · 推送 2026-12-23 · [GitHub](https://github.com/langchain-ai/langsmith-java) · 组织维护

**给 Java 开发者接入 LangSmith 平台 REST API 的官方 SDK**

从 Java 应用访问 LangSmith REST API 的 SDK，经 Maven Central 分发，要求 Java 8 及以上。支持通过系统属性或环境变量（LANGSMITH_API_KEY、LANGSMITH_ENDPOINT 等）配置客户端，提供同步与异步两种客户端、文件上传、原始响应读取、自动与手动分页、按 HTTP 状态码分类的异常体系，并内置指数退避重试（默认 2 次）与 90 秒超时。依赖 Jackson 进行 JSON 序列化，带版本兼容检查；附 ProGuard/R8 keep 规则与可运行的示例模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 访问 LangSmith REST API，支持同步/异步客户端
- 环境变量或系统属性配置，内置重试与超时机制
- 自动分页（autoPager）与文件上传（Path/InputStream/byte[]）
- 按 HTTP 状态码抛出分类异常，支持 ProGuard/R8

## 适用场景

- 在 Java 后端中查询和上报 LangSmith 的 run 追踪数据
- 为 LangSmith 平台构建 Java 侧的集成或内部工具
- 上传评估数据集示例文件到 LangSmith

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: The LangSmith Java SDK provides convenient access to the LangSmith REST API from applications written in Java.
> L8: To learn more about LangSmith, check out the docs.

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/langsmith-java 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-21", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-27 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `97f40a64209f` · [字段定义](../../DATASET.md)*
