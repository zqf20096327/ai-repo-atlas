# stufently/gpt-web-gateway

⭐ 21 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/stufently/gpt-web-gateway) · [官网](https://stufently.github.io/gpt-web-gateway/) · 个人维护 · 中文 README

**将 ChatGPT 网页会话封装为 OpenAI 兼容 API 的自托管网关**

以 patchright 驱动的真实 Chrome 浏览器操作 ChatGPT.com 网页界面，并将其暴露为 OpenAI 兼容 REST 端点：chat completions（含 instant/standard/extended/pro 思考模式）、图像生成与编辑、SSE 流式输出、conversation_id 多轮会话。运行机制包括请求队列、类型化错误、Prometheus 指标、存活检测与浏览器自愈重置、层级配额自动降级。限制：自动化 ChatGPT UI 违反 OpenAI 使用条款可能导致账号封禁；需 Plus/Pro 订阅账号；部署必须设置 API_KEY 否则浏览器可被远程操控。Docker 与 docker-compose 部署，Node.js 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- patchright + 真实 Chrome 驱动 ChatGPT 网页会话，暴露 OpenAI 兼容端点
- 图像生成与编辑（multipart 上传、参考图、批量至 10、宽高比）
- 思考模式 applied 回显块与 Pro→Extra High 配额自动降级
- Prometheus 指标、存活端点、卡死检测与浏览器自愈重置

## 适用场景

- 为已有 OpenAI SDK 的客户端接入 ChatGPT 订阅账号的能力
- 自托管环境中以 REST 方式调用 ChatGPT 的文本与图像功能
- 需要多轮会话与流式输出的应用集成

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI-compatible API gateway backed by the **ChatGPT.com web UI**. A headless
> L93: |POST|`/v1/chat/completions`|Chat Completions-compatible text chat; `thinking_mode`: `instant` / `standard` / `exte

## 星数曲线

```mermaid
xychart-beta
    title "stufently/gpt-web-gateway 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-07", "2026-12-24"]
    y-axis "stars" 15 --> 22
    line [16, 18, 19, 20, 21, 21]
```

2026-11-25 16 → 2026-12-24 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b2d17ffb4659` · [字段定义](../../DATASET.md)*
