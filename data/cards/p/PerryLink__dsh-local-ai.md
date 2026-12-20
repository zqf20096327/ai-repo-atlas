# PerryLink/dsh-local-ai

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-local-ai) · [官网](https://www.npmjs.com/package/dsh-local-ai) · 个人维护 · 中文 README

**把 Ollama 本地模型接入 DeepSeek Harness 的路由插件**

一个无 UI 的 DeepSeek Harness 社区插件：通过 ctx.llm.registerAdapter 注册 ollama provider 路由，提供五个工具（ollama_list/show/pull/remove/health）负责本地模型的发现、拉取、删除、详情查看与健康检查，/ollama 命令给出状态总览。按任务类型、关键词或 always 规则把请求分流到本地模型，本地路由在产出首个 token 前失败时自动回退云端；一切走 Ollama HTTP API，不捆绑模型文件。pull/remove 默认需宿主审批。面向使用 DeepSeek Harness 且想在本地运行模型的开发者。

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

- 五个工具管理本地模型：发现、拉取、删除、详情、健康检查
- 按任务类型/关键词路由到本地模型，失败自动回退云端
- 支持 OpenAI 兼容本地后端：LM Studio、vLLM、llama.cpp server
- /ollama 一键状态总览；pull/remove 默认需宿主审批

## 适用场景

- 让 DeepSeek Harness 中压缩、会话标题等任务走本地模型
- Ollama 宕机时对话自动回退云端不中断
- 离线或注重隐私环境下把请求留在本地模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: 无 UI 的纯 host 插件：发现、拉取、删除、查看本地模型，按任务类型或关键词分流，`/ollama` 一键状态总览，全部装在一个 bundle 里。
> L46: , `dsh-local-ai` 把 Ollama 变成 DeepSeek Harness 的一等本地模型提供方：注册 `ollama` provider 路由，按任务类型或关键词把请求分流到本地模型，并在本地路由产出内容前失败时
> L96: - **官方适配器** —— 通过 `ctx.llm.registerAdapter`（`LlmAdapter`）注册 `ollama` provider 路由，支持配置模型映射与 temperature / max-tokens

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-local-ai 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-16", "2026-12-20"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-21 26 → 2026-12-20 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `840b681ccf85` · [字段定义](../../DATASET.md)*
