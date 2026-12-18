# openai/openai-python

⭐ 32,407 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI 官方 Python SDK：从 Python 应用访问 OpenAI REST API**

OpenAI 官方维护的 Python 3.10+ 库，由 OpenAPI 规范自动生成，封装对 OpenAI REST API 的访问。提供同步与异步（HTTPX2，可选 aiohttp 传输）客户端、全量请求/响应类型定义、SSE 流式响应、Realtime API 的 WebSocket 连接、文件上传、分页迭代与 Webhook 签名校验。支持 API key 与云环境工作负载身份认证（Kubernetes/Azure/GCP/X.509 mTLS）。通过 PyPI 安装，API 参考见 api.md。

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

- 同步与异步客户端，默认 HTTPX2 传输，可切换 aiohttp
- Responses API、Vision、流式响应与 Realtime WebSocket 支持
- Kubernetes/Azure/GCP/X.509 多种工作负载身份认证方式
- Webhook 签名校验与 TypedDict/Pydantic 类型定义

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本或分析图像
- 构建需要音频输入输出的低延迟多模态对话应用
- 在云托管环境中用短期令牌替代长期 API key 进行认证
- 接收并校验 OpenAI Webhook 事件回调

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L26: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 32169 --> 32416
    line [32189, 32202, 32206, 32210, 32215, 32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345, 32348, 32354, 32365, 32373, 32385, 32396]
```

2026-11-19 32,189 → 2026-12-18 32,396（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `10d7d6176e59` · [字段定义](../../DATASET.md)*
