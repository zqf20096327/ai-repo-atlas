# mock-server/mockserver-monorepo

⭐ 5,031 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mock-server/mockserver-monorepo) · [官网](https://www.mock-server.com) · 个人维护

**给开发者测试用的 HTTP(S) mock 服务器与代理**

MockServer 是面向开发与测试的 HTTP(S) mock 服务器和代理：单端口自动识别 HTTP/1.1、HTTP/2、gRPC、WebSocket、TCP 等协议，可返回预设/模板/回调响应，也可作为代理记录、检查、修改实时流量，并按需注入延迟、断连与错误做混沌测试。支持从 OpenAPI/Swagger 规范生成 mock，提供 Java/Node/Python 等多语言客户端，可经 Docker、Homebrew、Helm、JAR 等方式运行；运行需 Java 17+（官方 Docker 镜像自带 JVM）。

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

- 单端口自动识别 HTTP/1.1、HTTP/2、gRPC、WebSocket、TCP 协议
- 支持注入延迟、断连与错误的混沌测试
- 从 OpenAPI/Swagger 规范生成 mock
- 内置 OpenAI/Anthropic/Gemini/Bedrock/Azure OpenAI/Ollama 聊天 API 的 mock 与 MCP 服务器

## 适用场景

- mock 应用依赖的第三方 HTTP API 进行测试
- 作为记录/回放代理检查并修改实时流量
- 注入故障验证应用容错表现
- 离线 mock 模型响应以可重复方式评估 AI agent

## 场景标签

 · 领域:软件开发/测试工具

## 证据(README 行号)

> L8: **MockServer mocks, records, and chaos-tests any HTTP(S) dependency your application talks to — one binary, no per-p
> L15: - **Mock AI too** — chat-completion APIs for OpenAI, Anthropic, Gemini, Bedrock, Azure OpenAI and Ollama (including
> L84: **Runtime:** Java 17+ (raised from Java 11 in MockServer 6.0.0 — see the Java 17 / Jakarta upgrade guide; pin to `5

## 星数曲线

```mermaid
xychart-beta
    title "mock-server/mockserver-monorepo 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5018 --> 5033
    line [5019, 5020, 5022, 5023, 5025, 5027, 5025, 5024, 5025, 5027, 5028, 5029, 5030, 5032, 5031, 5031]
```

2026-12-03 5,019 → 2027-01-01 5,031（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `cf3f43c73d16` · [字段定义](../../DATASET.md)*
