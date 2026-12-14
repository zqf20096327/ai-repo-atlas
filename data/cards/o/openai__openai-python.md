# openai/openai-python

⭐ 32,354 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**给 Python 开发者接入 OpenAI API 的官方 SDK**

OpenAI 官方 Python 库，供 Python 3.10+ 应用访问 OpenAI REST API：为全部请求参数与响应字段提供类型定义，提供同步与异步客户端，支持 Responses API、流式响应（SSE）、Realtime WebSocket、视觉输入、文件上传、自动分页、Webhook 签名验证与分级错误异常。另提供 Kubernetes/Azure/GCP 等工作负载身份认证与 X.509 mTLS 令牌交换。由 OpenAPI 规范生成，通过 PyPI 安装。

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

- 同步与异步客户端，全量类型定义（TypedDict/Pydantic）
- 流式响应与 Realtime WebSocket API 支持
- 工作负载身份认证：K8s/Azure/GCP 短期令牌与 X.509 mTLS
- Webhook 签名验证（unwrap/verify_signature）

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本
- 构建低延迟多模态语音/文字实时对话应用
- 在云托管自动化环境中用短期令牌替代长期 API key
- 接收并验证 OpenAI Webhook 事件

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L26: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 32150 --> 32372
    line [32168, 32180, 32183, 32189, 32202, 32206, 32210, 32215, 32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345, 32348, 32354]
```

2026-11-15 32,168 → 2026-12-14 32,354（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3567302b5562` · [字段定义](../../DATASET.md)*
