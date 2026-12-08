# openai/openai-python

⭐ 32,317 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI REST API 的官方 Python SDK**

由 OpenAI 官方提供的 Python 库，从 Python 3.10+ 应用访问 OpenAI REST API，由 OpenAPI 规范生成，包含全部请求参数与响应字段的类型定义，提供基于 HTTPX2 的同步与异步客户端。支持流式响应（SSE）、Realtime WebSocket 接口、自动分页迭代器、TypedDict 嵌套参数、文件上传、webhook 签名校验，以及 Kubernetes/Azure/GCP 负载身份与 X.509 mTLS 等多种认证方式。通过 pip 从 PyPI 安装。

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

- 由 OpenAPI 规范生成的官方 SDK，含全量类型定义
- 同步与异步双客户端，可选 aiohttp 传输
- 支持 SSE 流式、Realtime WebSocket、自动分页
- 多种认证方式：API key、云负载身份、X.509 mTLS、webhook 签名校验

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本
- 构建实时多模态对话应用（Realtime API）
- 在云托管环境（Kubernetes/Azure/GCP）中用短时令牌认证调用 API
- 处理 OpenAI webhook 事件并校验签名

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L209: The retained `client.beta.realtime` interface does not exchange workload-identity tokens or sign Bedrock requests.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 32057 --> 32340
    line [32080, 32109, 32119, 32135, 32147, 32159, 32168, 32180, 32183, 32189, 32202, 32206, 32210, 32215, 32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32317]
```

2026-11-08 32,080 → 2026-12-08 32,317（+237）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f63280233862` · [字段定义](../../DATASET.md)*
