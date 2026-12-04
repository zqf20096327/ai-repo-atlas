# openai/openai-node

⭐ 11,296 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**OpenAI 官方 JS/TS SDK：在 Node/浏览器中接入 OpenAI API**

由 OpenAPI 规范生成的 OpenAI 官方 TypeScript/JavaScript 库，封装 OpenAI REST API。覆盖 Responses API 文本生成、图像分析、多轮对话状态管理、SSE 流式响应、文件上传、Webhook 签名校验、自动重试与超时、请求分页、Realtime WebSocket 会话等。身份认证除 API key 外支持 Kubernetes/Azure/GCP 的 workload identity 短期令牌与 X.509 证书。另提供 Azure OpenAI 与 Amazon Bedrock 兼容端点的接入方式。通过 npm 安装，可直接从 Deno 导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Responses API 文本生成与多轮对话状态管理
- SSE 流式响应与 Realtime WebSocket 多模态会话
- Kubernetes/Azure/GCP workload identity 与 X.509 证书认证
- 自动重试、超时配置、自动分页与请求 ID 追踪

## 适用场景

- 在 Node.js 或浏览器应用中调用 OpenAI 模型生成文本
- 构建低延迟的多模态实时对话应用
- 在 Azure OpenAI 或 Amazon Bedrock 环境下复用同一 SDK
- 为云托管环境配置短期令牌认证替代长期 API key

## 场景标签

 · 领域:LLM 基础设施/API SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L7: It is generated from our OpenAPI specification.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 11234 --> 11301
    line [11242, 11244, 11239, 11256, 11258, 11259, 11260, 11265, 11266, 11267, 11269, 11274, 11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296]
```

2026-11-01 11,242 → 2026-12-04 11,296（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fc40fda95c33` · [字段定义](../../DATASET.md)*
