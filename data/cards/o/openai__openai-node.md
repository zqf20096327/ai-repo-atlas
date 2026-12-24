# openai/openai-node

⭐ 11,335 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**OpenAI API 的官方 TypeScript/JavaScript SDK**

由 OpenAPI 规范生成的官方客户端库，从 TypeScript 或 JavaScript 访问 OpenAI REST API。覆盖 Responses API 文本生成、多轮对话状态管理、工具结果中的音频输入、图像分析、SSE 流式响应、文件上传、Webhook 签名验证、自动重试与超时配置、请求 ID 调试与自动分页。支持 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 客户端证书（Node.js 需可选 undici）。通过 npm 安装，也可在 Deno 中直接从 npm 导入。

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

- Responses API、流式响应、文件上传与 Webhook 验证的官方封装
- 支持 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 证书（Node.js）
- 默认 2 次指数退避自动重试、10 分钟默认超时与 AbortSignal 取消
- 提供 _request_id 与 .withResponse() 用于请求调试

## 适用场景

- 在 Node.js/Deno 项目中接入 OpenAI 模型生成文本与图像分析
- 构建带流式输出的对话应用
- 在云端托管环境用短期令牌替代长期 API key 做认证
- 处理 OpenAI Webhook 事件并验证签名

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L1: # OpenAI TypeScript and JavaScript API Library
> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11271 --> 11340
    line [11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11308, 11307, 11309, 11311, 11313, 11314, 11318, 11317, 11320, 11324, 11329, 11332, 11335]
```

2026-11-25 11,276 → 2026-12-24 11,335（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8382846df808` · [字段定义](../../DATASET.md)*
