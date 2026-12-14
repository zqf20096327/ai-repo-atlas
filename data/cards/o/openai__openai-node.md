# openai/openai-node

⭐ 11,313 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**OpenAI 官方 TypeScript/JavaScript API 库：在 Node/Deno 中接入 OpenAI API**

从 OpenAPI 规范生成的官方 SDK，供 TypeScript/JavaScript 项目调用 OpenAI REST API。覆盖 Responses API 文本生成、视觉分析、多轮对话状态管理、SSE 流式响应、文件上传、Webhook 签名验证、自动分页、Realtime WebSocket 会话。内置按状态码分类的错误体系、默认 2 次指数退避重试、10 分钟默认超时、AbortSignal 取消与 _request_id 追踪。支持 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 客户端证书（仅 Node.js，需可选 undici）。通过 npm 安装，Deno 可直接从 npm 导入。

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

- 从 OpenAPI 规范生成的官方 TypeScript/JavaScript SDK
- 支持 SSE 流式响应、自动分页与 Realtime WebSocket 多模态会话
- 工作负载身份认证：Kubernetes 服务账户、Azure 托管标识、GCP 元数据及 X.509 证书
- 内置错误分类、自动重试、超时配置、请求取消与 webhook 签名验证

## 适用场景

- 在 Node.js/Deno 应用中调用 OpenAI 模型生成文本、分析图像
- 构建低延迟语音/文本多模态对话应用
- 在云环境（K8s/Azure/GCP）中以短期令牌替代长期 API key 进行认证
- 处理 OpenAI webhook 事件并验证签名

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 11262 --> 11317
    line [11266, 11267, 11269, 11274, 11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11308, 11307, 11309, 11311, 11313]
```

2026-11-15 11,266 → 2026-12-14 11,313（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ac7dfa6e07f9` · [字段定义](../../DATASET.md)*
