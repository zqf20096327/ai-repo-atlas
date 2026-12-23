# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**让 DeepSeek Harness 路由到本地 Ollama 模型的插件**

面向 DeepSeek Harness 的社区插件（与官方无关），通过 ctx.llm.registerAdapter 将本机 Ollama 及 OpenAI 兼容本地后端注册为一等模型提供方。提供 ollama_list/show/pull/remove/health 五个管理工具与 /ollama 状态命令，支持按 purpose、关键词或 always 规则将请求分流到本地模型，本地在首个 token 前失败时自动回退云端。依赖 DSH >=0.3.0-rc.4 与 Node >=24.9.0，拉取/删除模型默认需用户审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个本地模型管理工具：发现、详情、拉取、删除与健康检查
- 按任务类型或关键词路由到本地模型，失败自动回退云端
- 支持接入 LM Studio、vLLM、llama.cpp 等 OpenAI 兼容本地后端
- IMAGE_OFFLOAD_REQUIRED 错误直接抛出以防止图片外发云端

## 适用场景

- 把会话压缩等固定任务分流到本地模型以离线运行
- 让包含敏感关键词的请求固定走本地模型
- 用 /ollama 命令查看本机模型列表与运行状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L48: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-16", "2026-12-23"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-24 27 → 2026-12-23 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `33bfa2d66d01` · [字段定义](../../DATASET.md)*
