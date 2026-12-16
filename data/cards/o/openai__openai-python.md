# openai/openai-python

⭐ 32,373 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI API 官方 Python SDK：接入 OpenAI 模型的客户端库**

官方 Python 库，从 Python 3.10+ 应用访问 OpenAI REST API，由 OpenAPI 规范自动生成。提供全部请求参数与响应字段的类型定义、同步与异步客户端（基于 HTTPX2）、SSE 流式响应、Realtime WebSocket 接口、自动分页、文件上传、webhook 签名验证与结构化错误处理。另支持工作负载身份认证（Kubernetes/Azure/GCP 短期令牌与 X.509 mTLS）。通过 pip 从 PyPI 安装，使用需 OpenAI API key。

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

- 同步与异步双客户端，含类型定义与编辑器自动补全
- SSE 流式响应与 Realtime WebSocket（文本/音频、function calling）
- 自动分页、文件上传与 webhook 签名验证
- 工作负载身份认证：K8s/Azure/GCP 短期令牌与 X.509 mTLS

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本、分析图像
- 构建低延迟多模态实时语音对话应用
- 在云环境（K8s/Azure/GCP）中以短期令牌安全接入 API
- 处理 webhook 事件并验证其来源

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L7: and offers both synchronous and asynchronous clients powered by HTTPX2.
> L9: It is generated from our OpenAPI specification.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c60c8e7fefdd` · [字段定义](../../DATASET.md)*
