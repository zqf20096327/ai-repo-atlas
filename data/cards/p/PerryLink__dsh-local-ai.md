# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**把 Ollama 本地模型接入 DeepSeek Harness 并按规则分流的路由插件**

DeepSeek Harness 的无 UI host 插件：通过 ctx.llm.registerAdapter 将本机 Ollama 与任意 OpenAI 兼容本地后端注册为一等提供方，提供 5 个模型管理工具（发现、详情、拉取、删除、健康检查）与 /ollama 状态命令；支持按 purpose、关键词或 always 规则把请求分流到本地，本地在首个 token 前失败时自动回退云端。要求 Node >=24.9，默认不劫持任何请求，拉取/删除模型默认需用户审批。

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

- 通过 registerAdapter 将 Ollama 与 LM Studio/vLLM/llama.cpp 注册为一等提供方
- 按任务类型、关键词或 always 规则分流，首个 token 前失败自动回退云端
- 5 个 ollama_ 前缀工具覆盖模型发现、拉取、删除与健康检查
- 拉取/删除默认 fail-closed 审批，错误输出自动脱敏

## 适用场景

- 把长会话压缩等后台任务卸载到本地模型
- 包含敏感关键词的请求固定路由到本地以避免外发
- 本地服务重启或离线时不打断与云端模型的正常对话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L48: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-28 28 → 2026-12-27 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d71fb7bcac27` · [字段定义](../../DATASET.md)*
