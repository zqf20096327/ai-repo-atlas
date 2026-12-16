# openai/openai-node

⭐ 11,318 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**OpenAI API 的官方 JavaScript/TypeScript SDK**

由 OpenAI 生成的 TypeScript/JavaScript 官方库，封装 OpenAI REST API：提供 Responses API 的文本与图像调用、SSE 流式响应、文件上传、WebSocket Realtime 会话、自动分页、错误分类与自动重试（默认 2 次、指数退避）、超时与请求取消、请求 ID 记录及 webhook 签名校验等机制。面向在 Node.js/Deno 等环境接入 OpenAI API 的开发者，通过 npm 安装，另支持 Kubernetes/Azure/GCP 工作负载身份认证替代长期 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 OpenAI REST API，从 OpenAPI 规范生成
- 支持 SSE 流式响应与 WebSocket Realtime API（文本/音频/函数调用）
- 内置错误分类、自动重试、超时配置与请求取消（AbortSignal）
- 支持 Kubernetes/Azure/GCP 工作负载身份与 X.509 证书认证

## 适用场景

- 在 Node.js 或 Deno 应用中调用 OpenAI 模型生成文本
- 构建低延迟多模态语音对话应用
- 为 API 调用配置云环境的短期凭证认证
- 在服务端校验 OpenAI webhook 事件签名

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 11262 --> 11323
    line [11267, 11269, 11274, 11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11308, 11307, 11309, 11311, 11313, 11314, 11318]
```

2026-11-17 11,267 → 2026-12-16 11,318（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2c3dd5a7dacb` · [字段定义](../../DATASET.md)*
