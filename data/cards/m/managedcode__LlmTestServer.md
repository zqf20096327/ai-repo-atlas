# managedcode/LlmTestServer

⭐ 18 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/managedcode/LlmTestServer) · [官网](https://llmtest.managed-code.com) · 组织维护

**本地 LLM API 模拟服务器：为测试提供确定性脚本化响应**

本地运行的测试服务器，以 OpenAI、Anthropic、Gemini 等 13 个 provider 命名空间模拟 LLM API，返回测试预先脚本化的响应；应用保留官方 SDK，仅更改 base URL。提供队列式回复、流式输出、工具调用、429 限流与内容过滤脚本、会话分支 DSL，并内置 token 计量与 prompt-cache 命中展示的 dashboard。服务器从不调用真实模型。通过 Docker 镜像或 .NET Aspire 集成启动，.NET 生态另有 4 个 NuGet 包，其他语言走 admin API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以固定脚本返回响应，多次运行结果一致
- 会话分支 DSL：按条件、备选路径与循环选择下一回复
- dashboard 分解 token 构成（system prompt/工具 schema/历史）与 prompt-cache 命中
- 支持脚本化限流(429)、内容过滤、工具故障与多模态端点

## 适用场景

- 为 .NET/Python/TS 应用编写不调用真实模型的集成测试
- 在 CI 中复现限流、内容过滤与工具故障场景
- 检查应用请求的 token 构成与 prompt-cache 使用情况
- 并行测试中用隔离会话模拟多轮对话分支

## 场景标签

 · 领域:开发者工具/LLM 测试

## 证据(README 行号)

> L22: LLM Test Server is a local server that answers like an LLM provider — OpenAI, Anthropic, Gemini and ten more — but
> L30: - **Any stack.** NuGet packages and an Aspire integration for .NET; one Docker image for everything else.
> L268: The server never calls a real model, and nothing is hidden behind retries or randomness.

## 星数曲线

```mermaid
xychart-beta
    title "managedcode/LlmTestServer 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 20
    line [13, 16, 19, 18, 18]
```

2026-12-03 13 → 2027-01-01 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `40e7559a12fa` · [字段定义](../../DATASET.md)*
