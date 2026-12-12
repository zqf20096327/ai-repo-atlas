# openai/openai-python

⭐ 32,348 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**Python 开发者接入 OpenAI REST API 的官方 SDK**

从 OpenAPI 规范生成的官方 Python 库，为 OpenAI REST API 提供类型定义、同步与异步客户端（基于 HTTPX2）。覆盖 Responses API 文本生成、图像理解、流式响应、Realtime WebSocket 多模态会话、分页迭代器、文件上传、webhook 签名校验与统一错误类型。支持 API key、python-dotenv 环境变量，以及 Kubernetes/Azure/GCP 工作负载身份与 X.509 mTLS 认证。要求 Python 3.10+。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 100,199 位贡献者
- 涨星:近 1 天 **+7**(自 20261016 起算)
- 安装:pypi 包 `openai` 月下载 295,856,631
- 平台:— · 协议:OPENAI-API

## 能力要点

- 同步与异步双客户端，HTTPX2 默认、可选 aiohttp 传输
- 支持 API key、K8s/Azure/GCP 工作负载身份与 X.509 mTLS 认证
- 流式响应（SSE）与 Realtime WebSocket 音视频多模态会话
- webhook 签名验证与分页、文件上传、类型化请求响应

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本
- 构建基于 Realtime API 的低延迟语音对话应用
- 在云上自动环境中用短时令牌替代长期 API key
- 处理 OpenAI webhook 事件并校验签名

## 场景标签

 · 领域:LLM 基础设施/API SDK

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L26: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 32128 --> 32364
    line [32147, 32159, 32168, 32180, 32183, 32189, 32202, 32206, 32210, 32215, 32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345]
```

2026-11-13 32,147 → 2026-12-12 32,345（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `88a305ec8e75` · [字段定义](../../DATASET.md)*
