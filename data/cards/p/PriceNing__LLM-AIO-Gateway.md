# PriceNing/LLM-AIO-Gateway

⭐ 45 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/PriceNing/LLM-AIO-Gateway) · 个人维护 · 中文 README

**多上游 LLM API 统一网关，含视觉模型注入**

基于 FastAPI 的 LLM API 网关，用一个服务代理多个 OpenAI 兼容与 Anthropic 兼容上游。暴露 Chat Completions、旧版 Completions、Anthropic Messages、Responses 等端点；共享内部消息格式上运行结构化路由、被动 fallback、API Key 管理、reasoning 连续性缓存、工具调用修复与循环熔断。特色机制：视觉模型注入让纯文本模型处理图片（由配置的视觉模型生成描述后替换原图）；另含图像生成网关与 Web 管理面板，数据存 SQLite。Python 3.10–3.12 运行，不支持 3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一暴露 OpenAI/Anthropic/Responses 多协议端点，根路径与 /v1 双挂载
- 视觉模型注入：图片先由视觉模型转描述再交给纯文本模型
- 按用户名/Key/模型通配符的路由规则与按失败类型的 fallback 链
- 工具调用循环断路器与 reasoning_content 缓存回传

## 适用场景

- 用一个网关统一管理多个 LLM 上游与 API Key 分发
- 让仅支持文本的模型客户端获得图片输入能力
- 为 Claude Code / Codex 等客户端代理 Messages 或 Responses 接口
- 局域网内自建推理服务的统一接入与路由

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: LLM AIO Gateway 是一个基于 FastAPI 的统一 LLM API 网关，用一个服务代理多个 OpenAI 兼容和 Anthropic 兼容的上游提供商。它同时暴露 OpenAI Chat Completions、旧
> L15: |OpenAI / Anthropic 提供商|OpenAI 兼容提供商走 liteLLM；Anthropic 兼容提供商从内部 IR 直接投影到 Anthropic Messages 请求。|

## 星数曲线

```mermaid
xychart-beta
    title "PriceNing/LLM-AIO-Gateway 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-13 45 → 2026-12-12 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6593f0ecb907` · [字段定义](../../DATASET.md)*
