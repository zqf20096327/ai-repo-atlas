# openai/openai-node

⭐ 11,308 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**OpenAI API 的官方 TypeScript/JavaScript SDK**

从 OpenAPI 规范生成的官方 JS/TS 库，封装 OpenAI REST API，覆盖 Responses API 文本生成、视觉分析、SSE 流式响应、文件上传、Webhook 签名验证、自动重试/超时/取消、请求 ID 与自动分页，并提供 Realtime WebSocket 会话。面向在 Node.js、Deno 及浏览器兼容运行时中调用 OpenAI 模型的开发者。支持 workload identity（Kubernetes/Azure/GCP/X.509）等多种认证方式，另提供 Azure 与 Amazon Bedrock 端点接入入口。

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

- 官方生成的 TypeScript/JavaScript SDK，通过 npm 安装，支持 Deno 直接导入
- 覆盖 Responses API、Vision、SSE 流式、文件上传、Realtime WebSocket
- 内置错误分类、自动重试、超时配置、请求取消与自动分页
- 提供 Azure OpenAI 与 Amazon Bedrock 的端点接入入口

## 适用场景

- 在 Node.js/Deno 应用中调用 OpenAI 模型生成文本与分析图像
- 构建流式输出或多模态实时对话应用
- 在云托管环境中用短期令牌替代长期 API key 做认证

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L11: ## Installation
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11252 --> 11309
    line [11256, 11258, 11259, 11260, 11265, 11266, 11267, 11269, 11274, 11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11305]
```

2026-11-08 11,256 → 2026-12-08 11,305（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `80c48e4fe774` · [字段定义](../../DATASET.md)*
