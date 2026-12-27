# VolkanSah/How-to-OpenAI-compatible-API

⭐ 87 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/VolkanSah/How-to-OpenAI-compatible-API) · [官网](https://github.com/VolkanSah/How-to-OpenAI-compatible-API/) · 个人维护

**零依赖 PHP 聊天挂件，接入任意 OpenAI 兼容 API**

用 PHP + 原生 JS 实现的最小聊天前端：后端读取 config.php 或环境变量中的 base URL、key、模型名，转发 /chat/completions 流式请求并以 SSE 推给浏览器，前端支持流式输出、停止按钮、会话历史、每 IP 限流、同源 CORS、textContent 防 XSS。无需 Composer/npm/构建步骤，仅要求 PHP 7.4+ 的 curl 与 mbstring 扩展。面向想在自有站点挂接任意 OpenAI 兼容服务的开发者；README 说明不支持 OpenAI 专属问题排查，且接口无用户认证，公开暴露会消耗自身配额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Provider-neutral：改 base URL/key/model 即切换 OpenAI、OpenRouter、Ollama、LM Studio、llama.cpp、vLLM 等
- SSE 流式响应带停止按钮，会话历史随每次请求发送
- API key 仅存于服务端，system prompt 不可被客户端覆盖
- 零构建步骤：无 Composer、无 npm

## 适用场景

- 在自己的 PHP 网站中嵌入一个聊天窗口
- 本地运行 Ollama/LM Studio 等自托管模型并提供 Web 前端
- 多个 OpenAI 兼容服务商之间自由切换而不改前端代码

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A minimal, dependency-free chat widget (PHP + vanilla JS) that works with **any OpenAI-compatible API**: OpenAI, Ope
> L9: - Provider-neutral: just change the base URL, key and model
> L85: > **Note:** This project has been rewritten from an OpenAI-specific example into a

## 星数曲线

```mermaid
xychart-beta
    title "VolkanSah/How-to-OpenAI-compatible-API 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 84 --> 88
    line [85, 87, 87]
```

2026-11-28 85 → 2026-12-27 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7f68ec6f804d` · [字段定义](../../DATASET.md)*
