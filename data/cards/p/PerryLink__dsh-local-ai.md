# PerryLink/dsh-local-ai

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 组织维护 · 中文 README

**把 Ollama 等本地模型接入 DeepSeek Harness 并按规则路由、自动回退云端**

面向 DeepSeek Harness 的纯 host 插件：通过 ctx.llm.registerAdapter 将本机 Ollama 及任意 OpenAI 兼容本地后端（LM Studio、vLLM、llama.cpp）注册为一等提供方；提供 5 个模型管理工具（list/show/pull/remove/health）、/ollama 状态总览命令，支持按任务类型或关键词分流请求到本地，本地在首 token 前失败自动回退云端。含并发/超时治理、fail-closed 拉取删除审批与输出脱敏。安装依赖 DSH >=0.4.0-rc.1 与 Node 特定版本。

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

- 通过 ctx.llm.registerAdapter 将 Ollama 与 OpenAI 兼容本地后端注册为一等提供方
- 按 purpose/keywords/always 规则路由到本地，首 token 前失败自动回退云端
- ollama_list/show/pull/remove/health 五个模型管理工具与 /ollama 状态总览
- modelChangeApproval fail-closed 审批与错误输出脱敏

## 适用场景

- 让 agent 的会话压缩等任务走本地模型、失败回退云端
- 含敏感关键词的请求固定路由到本地以离线处理
- 在 DeepSeek Harness 中查看、拉取、清理本机 Ollama 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L56: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-28", "2026-12-31"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-01 28 → 2026-12-31 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8cebd5af2e8e` · [字段定义](../../DATASET.md)*
