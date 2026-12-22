# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**把 Ollama 本地模型接入 DeepSeek Harness 并按规则路由、失败回退云端的插件**

DeepSeek Harness 的无 UI host 插件：注册 `ollama` provider 路由适配器，提供五个工具（ollama_list/show/pull/remove/health）负责本地模型的发现、拉取、删除、查看与健康检查，`/ollama` 命令输出一屏状态总览。路由按任务类型（purpose）、关键词或 always 规则把请求分流到本地模型，首个可见 token 前失败自动回退云端。支持 LM Studio、vLLM、llama.cpp 作为 OpenAI 兼容后端，全部经 Ollama HTTP API，不捆绑模型文件。pull/remove 默认需宿主审批。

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

- 按任务类型或关键词路由到本地模型，首个 token 前失败自动回退云端
- 五个工具覆盖模型发现、拉取、删除与健康检查，/ollama 一键总览
- 支持 LM Studio / vLLM / llama.cpp 作为 OpenAI 兼容本地后端
- 支持模型自报 vision 能力时的图片路由（可关闭）

## 适用场景

- 在 DeepSeek Harness 中让指定类型请求走本地 Ollama 模型
- 离线或隐私场景下把 LLM 请求保留在本机
- 统一查看本地模型磁盘占用与健康状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **把 Ollama 接进 DeepSeek Harness，让本地模型成为可路由的一等提供方——请求按规则走本地，失败自动回退云端。**
> L96: - **官方适配器** —— 通过 `ctx.llm.registerAdapter`（`LlmAdapter`）注册 `ollama` provider 路由，支持配置模型映射与 temperature / max-tokens
> L98: - **本地路由** —— `model_route` 规则按任务类型（`purpose`）、不区分大小写的关键词或 `always` 分流，本地路由在产出内容前失败时自动回退云端。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-16", "2026-12-22"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-23 27 → 2026-12-22 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d1f56565b2a4` · [字段定义](../../DATASET.md)*
