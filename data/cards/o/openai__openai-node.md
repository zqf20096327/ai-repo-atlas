# openai/openai-node

⭐ 11,317 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**开发者调用 OpenAI REST API 的官方 TypeScript/JavaScript SDK**

OpenAI 官方 JavaScript/TypeScript 库，由 OpenAPI 规范生成，封装 REST API 的完整访问。覆盖 Responses API 文本生成、图像分析、SSE 流式响应、文件上传、Webhook 签名验证、自动分页、WebSocket 实时多模态会话，以及 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 证书。内置错误分类、指数退避重试（默认 2 次）、超时配置、请求取消与请求 ID 记录。支持 Azure OpenAI 端点。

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

- 由 OpenAPI 规范生成，访问 OpenAI REST API 的完整接口
- SSE 流式响应与 WebSocket Realtime 实时多模态会话
- Kubernetes/Azure/GCP 工作负载身份与 X.509 证书认证
- 自动重试、超时、取消、分页与请求 ID 调试支持

## 适用场景

- 在 Node.js/Deno 项目中调用 OpenAI 模型生成文本
- 构建低延迟语音/文本实时对话应用
- 为云端自动化环境配置短期令牌认证
- 验证并处理 OpenAI Webhook 事件

## 场景标签

 · 领域:LLM 基础设施/API SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L7: It is generated from our OpenAPI specification.
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11265 --> 11322
    line [11269, 11274, 11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11308, 11307, 11309, 11311, 11313, 11314, 11318, 11318]
```

2026-11-18 11,269 → 2026-12-17 11,318（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `25f84c582327` · [字段定义](../../DATASET.md)*
