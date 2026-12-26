# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**为 DeepSeek Harness 插件：把本地 Ollama 模型接入并按规则分流**

面向 DeepSeek Harness 的纯 host 服务插件，通过 ctx.llm.registerAdapter 把本机 Ollama 及 OpenAI 兼容本地后端注册为一等模型提供方。内置 5 个模型管理工具（list/show/pull/remove/health）与 /ollama 状态总览命令；支持按 purpose、关键词或 always 规则将请求路由到本地，本地在首个 token 前失败自动回退云端。提供并发队列、超时预算、fail-closed 变更审批与输出脱敏；route 默认为空，不静默改写请求。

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

- 5 个 ollama_ 前缀工具覆盖本地模型发现、详情、拉取、删除与健康检查
- 按 purpose/关键词/always 规则分流，首个 token 前失败自动回退云端
- 独立区分推理与压缩超时，maxConcurrentRequests 防并发打爆显存
- modelChangeApproval 默认开启，pull/remove 须用户审批

## 适用场景

- 把会话压缩等长文本任务卸载到本地模型执行
- 含敏感关键词的请求固定走本地，避免数据外发
- 本地服务离线时不打断正常对话，自动回退云端
- 通过 /ollama 一键查看本机模型与运行状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L48: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-27 28 → 2026-12-26 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1b4f44f9f182` · [字段定义](../../DATASET.md)*
