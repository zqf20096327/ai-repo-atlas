# PriceNing/LLM-AIO-Gateway

⭐ 45 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/PriceNing/LLM-AIO-Gateway) · 个人维护 · 中文 README

**统一 OpenAI/Anthropic 协议的 LLM API 网关，支持视觉注入**

基于 FastAPI 的自托管 LLM API 网关，用一个服务代理多个 OpenAI 兼容与 Anthropic 兼容上游，暴露 Chat Completions、Completions、Anthropic Messages、Responses 等端点。提供结构化路由规则与被动 fallback、API Key 与用户管理、工具调用修复与断路器、reasoning 缓存回传，以及视觉模型注入——将图片交由配置的视觉模型生成文本描述后转给纯文本模型。另支持图像生成网关（含 ComfyUI 工作流映射）、Web 管理面板、SQLite 存储与请求日志脱敏。面向自建/局域网部署的多上游统一接入场景。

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

- 统一代理 OpenAI 兼容与 Anthropic 兼容上游，多协议端点并存
- 视觉模型注入：图片转文本描述供纯文本模型使用
- 按用户/Key/模型通配符的路由规则与按失败类型的 fallback 链
- 内置 Web 管理面板与 SQLite 存储，支持 dry-run 调试路由

## 适用场景

- 在局域网/自建部署中把多个上游模型统一成一套 API
- 让 Claude Code、Codex、OpenCode 等客户端走自配的模型池
- 给纯文本模型补上图片理解能力
- 按用户或 Key 将请求透明重定向到指定模型/提供商

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L6: LLM AIO Gateway 是一个基于 FastAPI 的统一 LLM API 网关，用一个服务代理多个 OpenAI 兼容和 Anthropic 兼容的上游提供商。它同时暴露 OpenAI Chat Completions、旧
> L8: 当前代理核心基于统一内部消息格式：所有客户端协议先转换为 `InternalRequest` / `InternalMessage`，再进入共享策略层。策略层会产出结构化 `RoutingDecision`，随后由上游适配器发送给 
> L15: |OpenAI / Anthropic 提供商|OpenAI 兼容提供商走 liteLLM；Anthropic 兼容提供商从内部 IR 直接投影到 Anthropic Messages 请求。|

## 星数曲线

```mermaid
xychart-beta
    title "PriceNing/LLM-AIO-Gateway 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-08 45 → 2026-12-08 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4187da147990` · [字段定义](../../DATASET.md)*
