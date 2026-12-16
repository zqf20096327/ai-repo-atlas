# openai/openai-python

⭐ 32,385 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI API 的官方 Python SDK：让开发者调用 OpenAI 服务**

OpenAI 官方发布的 Python 库，提供对 OpenAI REST API 的访问，要求 Python 3.10+，由 OpenAPI 规范生成。包含全部请求参数与响应字段的类型定义、同步与异步客户端（基于 HTTPX2）、流式 SSE 响应、自动分页、文件上传、webhook 签名校验，以及 Kubernetes/Azure/GCP 工作负载身份与 X.509 mTLS 等认证方式，并覆盖 Realtime WebSocket API 与错误处理。通过 PyPI 安装。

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

- 提供同步与异步客户端（HTTPX2，可选 aiohttp 传输）
- 支持流式 SSE 响应与自动分页迭代器
- 工作负载身份认证：K8s 服务账号、Azure 托管标识、GCP、X.509 mTLS
- 提供 webhook 签名校验与 TypedDict/Pydantic 类型定义

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本
- 构建低延迟多模态实时对话应用（Realtime API）
- 在云环境（K8s/Azure/GCP）中以短期令牌认证接入 API

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L1: # OpenAI Python API library
> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L19: pip install openai

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 32161 --> 32392
    line [32180, 32183, 32189, 32202, 32206, 32210, 32215, 32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345, 32348, 32354, 32365, 32373]
```

2026-11-17 32,180 → 2026-12-16 32,373（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fcda708c5cce` · [字段定义](../../DATASET.md)*
