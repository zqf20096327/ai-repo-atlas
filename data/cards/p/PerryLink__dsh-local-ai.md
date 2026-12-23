# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**DSH 插件：把 Ollama 本地模型接入为可路由提供方并自动回退云端**

面向 DeepSeek Harness 的无 UI host 插件，通过 ctx.llm.registerAdapter 将本机 Ollama 及任意 OpenAI 兼容本地后端（LM Studio、vLLM、llama.cpp）注册为一等 LlmAdapter 提供方。提供 5 个模型管理工具（list/show/pull/remove/health）、/ollama 状态总览命令，以及按 purpose、关键词或 always 的本地分流规则；本地后端在首个 token 前失败或超时自动回退云端。含并发队列与超时治理、拉取/删除的 fail-closed 审批、错误输出脱敏；route 默认为空，不静默改写请求。依赖 DSH >=0.3.0-rc.4 与 Node >=24.9.0。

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

- 通过 ctx.llm.registerAdapter 注册 ollama 与 openai:<name> 本地提供方，无需修改宿主内核
- 规则驱动分流（purpose/keywords/always），首个 token 前失败自动回退云端
- 内置 ollama_list/show/pull/remove/health 五个管理工具与 /ollama 状态命令
- 拉取与删除默认 fail-closed 审批，错误信息剥离 userinfo 与密钥参数

## 适用场景

- 把长会话压缩等任务卸载到本地模型以降低云端调用
- 含敏感关键词的请求固定路由到本地模型，防止数据外发
- 本地服务重启或离线时不打断与 agent 的正常对话
- 统一查看与管理本机 Ollama 模型的安装、运行与健康状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L46: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l
> L47: - **规则驱动分流与自动回退**：支持按 `purpose`（`compaction` / `session-title`）、不区分大小写的 `keywords` 或 `always` 将请求路由到本地模型；首个 token 产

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `501ecf4e08aa` · [字段定义](../../DATASET.md)*
