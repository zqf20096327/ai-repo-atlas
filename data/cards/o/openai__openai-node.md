# openai/openai-node

⭐ 11,320 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-node) · [官网](https://www.npmjs.com/package/openai) · 组织维护

**给 JS/TS 开发者的 OpenAI API 官方 SDK 库**

OpenAI 官方发布的 JavaScript / TypeScript 库，由 OpenAPI 规范生成，提供对 OpenAI REST API 的访问。覆盖 Responses API 调用、多轮对话状态管理、工具结果中的音频处理、图像理解、流式响应（SSE）、文件上传、Webhook 签名验证、自动重试与超时配置、请求取消、请求 ID 记录和自动分页。支持 workload identity 认证（Kubernetes/Azure/GCP/X.509 证书），通过 npm 安装，也可在 Deno 中直接从 npm 导入。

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

- Responses API 调用与多轮对话历史管理辅助方法
- SSE 流式响应与自动分页
- Kubernetes/Azure/GCP/X.509 workload identity 认证
- Webhook 签名验证、自动重试、超时与请求取消

## 适用场景

- 在 Node.js/Deno 后端接入 OpenAI API 生成文本或分析图像
- 构建带流式输出与多轮对话的 LLM 应用
- 在云托管环境中用短期令牌替代长期 API key 做认证
- 验证 OpenAI Webhook 事件并解析载荷

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L5: This library provides convenient access to the OpenAI REST API from TypeScript or JavaScript.
> L7: It is generated from our OpenAPI specification.
> L31: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-node 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11269 --> 11324
    line [11275, 11273, 11274, 11275, 11276, 11280, 11285, 11286, 11288, 11292, 11293, 11296, 11300, 11301, 11305, 11308, 11307, 11309, 11311, 11313, 11314, 11318, 11317, 11320]
```

2026-11-20 11,275 → 2026-12-19 11,320（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c037ce83886` · [字段定义](../../DATASET.md)*
