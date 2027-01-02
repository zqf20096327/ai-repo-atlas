# PerryLink/dsh-local-ai

⭐ 31 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 组织维护 · 中文 README

**DeepSeek Harness 插件：把 Ollama 本地模型接入为一等提供方并按规则分流**

面向 DeepSeek Harness 的无 UI 纯 host 插件：通过 ctx.llm.registerAdapter 将本机 Ollama 与 OpenAI 兼容本地后端注册为一等提供方，内置 5 个模型管理工具（列出/详情/拉取/删除/健康检查）与 /ollama 状态总览命令；支持按 purpose、关键词或 always 规则将请求分流到本地，本地在首个 token 前失败自动回退云端。依赖 DSH 0.3/0.4 版本段与 Node ^24.22.3||>=26.13.1，经 dsh plugin 命令安装。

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

- 按任务类型/关键词路由本地模型，失败自动回退云端
- 5 个模型管理工具与 /ollama 一键状态总览
- ollama_pull/ollama_remove 默认 fail-closed 用户审批
- 输出自动脱敏：剥离 userinfo、密钥参数与控制字符

## 适用场景

- 把会话压缩等任务固定路由到本地模型以离线运行
- 含敏感关键词的请求不走云端、只走本地模型
- 管理本机 Ollama 模型的发现、拉取与清理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: `dsh-local-ai` 是面向 DeepSeek Harness 的无 UI 纯 host 本地模型插件。它通过 `ctx.llm.registerAdapter` 将本机 Ollama 与任意 OpenAI 兼容本地后端（
> L56: - **一等本地 `LlmAdapter` 提供方**：通过 `ctx.llm.registerAdapter` 注册 `ollama` 以及每个配置项对应的 `openai:<name>` 后端（LM Studio、vLLM、l

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-12-03 28 → 2027-01-02 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8af4d5db2ec0` · [字段定义](../../DATASET.md)*
