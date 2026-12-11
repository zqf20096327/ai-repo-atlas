# axium-lab/llm-mock

⭐ 33 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/axium-lab/llm-mock) · 组织维护

**自托管的多厂商 LLM API mock 服务器：无需真实 key 做集成测试**

为集成测试提供的本地 LLM 厂商 API 模拟服务器：通过改 baseURL 接入，应用代码零改动。模拟 OpenAI、Anthropic、Gemini、Gemini Enterprise、Azure 等七条 API 通道的端点、响应结构、错误封套与 SSE 流式约定，覆盖 chat completions、Responses API、Messages API、工具调用、embeddings、文件上传、批处理与 token 计数。响应确定性（id 为内容哈希），无状态设计；通过请求头控制指定回复或强制错误码。用 Bun 运行或 Docker 部署，另有免费托管实例。面向在 CI 中测试 LLM 集成的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七条厂商 API 通道，端点/错误封套/SSE 约定逐一对齐官方 SDK
- 响应确定性：id 为内容哈希，快照测试友好
- 请求头控制回复内容与强制 429/500/503/529 等错误状态
- 官方 openai/anthropic/google/azure SDK 在 CI 中作为客户端验证兼容性

## 适用场景

- CI 中测试 LLM 集成而不支付真实 API 费用
- 避免测试环境泄漏 API key
- 测试 SDK 的错误处理路径（限流、无效 key、内容过滤）
- 对依赖 LLM 的应用做快照测试

## 场景标签

 · 领域:LLM 基础设施/测试工具

## 证据(README 行号)

> L12: **A drop-in mock of LLM provider APIs for integration tests and open source projects. Change the `baseURL`, keep yo
> L36: - **Zero setup.** One Docker command, or `bun install && bun start`. The valid keys ship in the repo.
> L40: Each provider mounts under its own prefix and implements its own contract — its own auth scheme, its own error enve

## 星数曲线

```mermaid
xychart-beta
    title "axium-lab/llm-mock 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-12 29 → 2026-12-11 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `207e8082f90d` · [字段定义](../../DATASET.md)*
