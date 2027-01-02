# OragonLabs/oragon-sdk

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OragonLabs/oragon-sdk) · [官网](https://sdk-app.oragonlabs.com/docs) · 组织维护

**自托管 CPU/GPU 上的 LLM 与语音推理引擎及 Python SDK**

Oragon 提供一个推理引擎与配套 Python SDK：在同一台自有 CPU 或 GPU 机器上为多用户并发运行聊天、工具调用、JSON schema 输出、RAG 引用回答及语音代理（语音转文字、文字转语音、语音通话）。采用 continuous batching 与 prefix caching，提供 OpenAI 兼容 API，可经 oragon serve 或 Docker/Kubernetes 部署。SDK 为 Apache 2.0 开源，引擎闭源，年营收 100 万美元以下免费；首次启动需同意发送使用计数，不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- continuous batching 与 prefix caching，多请求共享长 system prompt
- 语音转文字、文字转语音与全双工语音代理，仅 CPU 即可运行
- OpenAI 兼容 API、工具调用 + MCP、schema 校验 JSON 输出
- SDK 开源 Apache 2.0，引擎闭源免费额度与年营收挂钩

## 适用场景

- 在自己的服务器上离线部署多用户聊天与函数调用代理
- 用语音代理接听电话或浏览器通话并调用业务函数
- 从文档生成带引用、可拒绝超范围问题的问答
- 无 GPU 的 Linux/Mac 机器上跑语音转写与合成

## 场景标签

`推理引擎` `语音 Agent` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5:  Production-grade inference engine for LLMs and voice.
> L71: Built on llama.cpp and vLLM.
> L63: SDK: Apache 2.0, open source. Engine: closed source, free up to US$1M a year in revenue. Details in LICENSING.md.

## 星数曲线

```mermaid
xychart-beta
    title "OragonLabs/oragon-sdk 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2027-01-01 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `71fa849478de` · [字段定义](../../DATASET.md)*
