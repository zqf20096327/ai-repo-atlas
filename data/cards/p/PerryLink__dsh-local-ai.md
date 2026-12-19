# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**把 Ollama 本地模型接入 DeepSeek Harness 的路由插件**

DeepSeek Harness 的社区插件（无 UI 的纯 host 插件），将 Ollama 注册为一等本地模型 provider：提供五个工具做本地模型的发现、拉取、删除、查看与健康检查，按任务类型或关键词把请求分流到本地模型，本地路由在产出内容前失败时自动回退云端，/ollama 命令输出一屏状态总览。全部通过 Ollama HTTP API 通信，不捆绑模型文件，不读取文件系统与凭据。针对 DSH 0.3.0-rc.1 开发测试，Node ^22.19 || >=24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 ollama provider 路由，按任务类型/关键词/always 规则分流，首 token 前失败自动回退云端
- 五个工具：ollama_list/show/pull/remove/health，pull/remove 默认需宿主审批
- OpenAI 兼容后端接入：LM Studio、vLLM、llama.cpp server 经同一 LlmAdapter 注册
- 配置支持模型映射、vision 能力探测、并发与队列超时

## 适用场景

- 在 DeepSeek Harness 中用本地模型处理特定任务并保留云端兜底
- 离线或隐私场景下让请求走本机 Ollama
- 统一查看本地模型状态、磁盘占用与健康情况

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **把 Ollama 接进 DeepSeek Harness，让本地模型成为可路由的一等提供方——请求按规则走本地，失败自动回退云端。**
> L46: , `dsh-local-ai` 把 Ollama 变成 DeepSeek Harness 的一等本地模型提供方：注册 `ollama` provider 路由，按任务类型或关键词把请求分流到本地模型，并在本地路由产出内容前失败时
> L96: - **官方适配器** —— 通过 `ctx.llm.registerAdapter`（`LlmAdapter`）注册 `ollama` provider 路由，支持配置模型映射与 temperature / max-tokens

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-16", "2026-12-19"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-20 26 → 2026-12-19 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ff2d814b52dc` · [字段定义](../../DATASET.md)*
