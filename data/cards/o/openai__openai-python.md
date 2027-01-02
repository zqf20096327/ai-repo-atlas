# openai/openai-python

⭐ 32,491 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI 官方 Python SDK：在 Python 中调用 OpenAI REST API**

从 OpenAPI 规范生成的官方 Python 库，为 OpenAI REST API 提供访问通道，包含全部请求参数与响应字段的类型定义，支持同步与异步客户端（默认 HTTPX2，可选 aiohttp 传输）。覆盖 Responses API、流式响应（SSE）、Realtime WebSocket API、文件上传、分页、Webhook 签名验证等功能；支持 API key、Kubernetes/Azure/GCP 工作负载身份及 X.509 mTLS 等多种认证方式。面向需要在 Python 应用中接入 OpenAI API 的开发者，要求 Python 3.10+。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 100,199 位贡献者
- 涨星:近 1 天 **+7**(自 20261016 起算)
- 安装:pypi 包 `openai` 月下载 295,856,631
- 平台:— · 协议:OPENAI-API

## 能力要点

- 同步与异步双客户端，类型定义覆盖全部请求/响应字段
- 支持 SSE 流式响应与 Realtime WebSocket 多模态会话
- 多种认证：API key、K8s/Azure/GCP 工作负载身份、X.509 mTLS
- Webhook 签名验证与分页迭代器

## 适用场景

- 在 Python 后端中调用 OpenAI 模型生成文本
- 构建低延迟语音/文本实时对话应用
- 在云端托管环境用短时令牌替代长期 API key 做认证

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L26: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32283 --> 32504
    line [32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345, 32348, 32354, 32365, 32373, 32385, 32396, 32407, 32412, 32421, 32431, 32461, 32469, 32444, 32447, 32456, 32466, 32478, 32486, 32486]
```

2026-12-03 32,301 → 2027-01-02 32,486（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d71465e3f414` · [字段定义](../../DATASET.md)*
