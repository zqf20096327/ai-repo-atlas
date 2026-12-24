# openai/openai-python

⭐ 32,469 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-python) · [官网](https://pypi.org/project/openai/) · 组织维护

**OpenAI 官方 Python SDK：从 Python 调用 OpenAI REST API**

OpenAI 官方维护的 Python 库，为 OpenAI REST API 提供访问接口，要求 Python 3.10+。由 OpenAPI 规范自动生成，包含全部请求参数与响应字段的类型定义，提供同步与异步（HTTPX2，可选 aiohttp 传输）客户端。覆盖 Responses API、Vision 图像输入、SSE 流式响应、Realtime WebSocket 多模态会话、文件上传、分页迭代、webhook 签名验证，以及 API key 之外的工作负载身份认证（K8s/Azure/GCP 令牌、X.509 mTLS）。PyPI 安装。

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

- 由 OpenAPI 规范生成的完整类型定义（TypedDict/Pydantic）与同步/异步客户端
- 支持 SSE 流式响应与 Realtime API（WebSocket 文本/音频双向）
- 工作负载身份认证：K8s 服务账户、Azure 托管标识、GCP、X.509 mTLS
- webhook 签名验证与幂等处理（unwrap/verify_signature）

## 适用场景

- 在 Python 应用中调用 OpenAI 模型生成文本、分析图像
- 构建低延迟多模态语音对话应用（Realtime API）
- 在云环境（K8s/Azure/GCP）中用短时令牌替代长期 API key
- 处理 OpenAI webhook 事件并校验来源签名

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+
> L7: and offers both synchronous and asynchronous clients powered by HTTPX2.

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-python 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32199 --> 32493
    line [32223, 32244, 32257, 32269, 32272, 32284, 32288, 32301, 32302, 32313, 32315, 32317, 32320, 32334, 32345, 32348, 32354, 32365, 32373, 32385, 32396, 32407, 32412, 32421, 32431, 32461, 32469]
```

2026-11-25 32,223 → 2026-12-24 32,469（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a75346d3302f` · [字段定义](../../DATASET.md)*
