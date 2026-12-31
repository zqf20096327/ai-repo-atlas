# mock-server/mockserver-monorepo

⭐ 5,031 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mock-server/mockserver-monorepo) · [官网](https://www.mock-server.com) · 个人维护

**面向开发/测试的 HTTP(S) mock 服务器与流量代理**

MockServer 用于在开发与测试中模拟应用的 HTTP(S) 依赖：可返回固定/模板/回调响应、从 OpenAPI 规范生成 mock，或作为代理记录、检查并修改真实流量，并支持注入延迟与错误做混沌测试。单端口自动识别 HTTP/1.1、HTTP/2、gRPC、WebSockets、TCP 等协议。针对 AI 场景提供 OpenAI、Anthropic、Gemini、Bedrock、Azure OpenAI、Ollama 的 chat-completion 模拟，并内置 MCP 服务器供 AI 编码助手驱动。运行时需 Java 17+，官方 Docker 镜像自带 JVM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单端口自动识别 HTTP/1.1、HTTP/2、gRPC、WebSockets、TCP，HTTP/3 为实验性支持
- 从 OpenAPI/Swagger 规范生成 mock，按方法、路径、headers、body 等匹配请求
- 内置混沌工程能力：注入延迟、断连与错误
- 模拟 OpenAI/Anthropic/Gemini/Bedrock/Azure OpenAI/Ollama 的 chat-completion API，内置 MCP 服务器

## 适用场景

- 在没有真实后端依赖的情况下测试应用的 API 调用
- 通过记录/回放代理检查并修改线上流量
- 模拟 AI 服务商接口以测试 LLM 应用
- 注入故障验证应用的容错行为

## 场景标签

 · 领域:开发测试/工具链

## 证据(README 行号)

> L8: **MockServer mocks, records, and chaos-tests any HTTP(S) dependency your application talks to — one binary, no per-p
> L15: - **Mock AI too** — chat-completion APIs for OpenAI, Anthropic, Gemini, Bedrock, Azure OpenAI and Ollama (including
> L84: **Runtime:** Java 17+ (raised from Java 11 in MockServer 6.0.0 — see the Java 17 / Jakarta upgrade guide; pin to `5

## 星数曲线

```mermaid
xychart-beta
    title "mock-server/mockserver-monorepo 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5017 --> 5033
    line [5018, 5019, 5020, 5022, 5023, 5025, 5027, 5025, 5024, 5025, 5027, 5028, 5029, 5030, 5032, 5031]
```

2026-12-02 5,018 → 2026-12-31 5,031（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `86941c23e1fb` · [字段定义](../../DATASET.md)*
