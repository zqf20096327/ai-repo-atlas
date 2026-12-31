# Kyyoa/9router-kyyoa

⭐ 10 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Kyyoa/9router-kyyoa) · 个人维护

**统一 API 网关：一个端点接入多家模型提供商**

基于 Decolua/9router 的 fork 版 LLM 网关，提供 OpenAI/Claude/Gemini 三种格式的兼容端点，将请求翻译并路由到上游提供商后流式返回。支持 OAuth、API key、免费层、Web cookie 与本地（Ollama、LM Studio 风格自托管节点）五类接入方式；除对话外还提供文生图、图生文、视频生成、TTS、STT、embeddings、网页搜索与抓取等 /v1 风格端点。本 fork 增加锁定参数的自定义模型、四模型并排对比与请求上下文压缩（Token Saver）。需 Node.js 22+ 与 npm，源码安装运行，状态存于本地 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Claude/Gemini 三种请求格式的兼容端点与格式翻译
- 五类接入方式：OAuth、API key、免费层、Web cookie、本地自托管节点
- 自定义模型可锁定 temperature/top-p/max-tokens
- 一次请求对比至多四个模型的速度/成本/输出

## 适用场景

- 用单一 API key 让多种 OpenAI 兼容客户端访问不同模型
- 本地通过 Ollama 或自托管节点接入网关统一管理
- 并排比较多个模型的速度与输出再选型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: One gateway, one API key, any model: an OpenAI-compatible endpoint that routes to Claude, GPT, Gemini, Kimi, Qwen, G
> L17: The gateway accepts a request in OpenAI, Claude or Gemini shape, translates it to whatever the target provider spea

## 星数曲线

```mermaid
xychart-beta
    title "Kyyoa/9router-kyyoa 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9725951a5bb0` · [字段定义](../../DATASET.md)*
