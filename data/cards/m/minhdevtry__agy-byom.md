# minhdevtry/agy-byom

⭐ 137 · Go · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/minhdevtry/agy-byom) · 个人维护

**为 Google Antigravity 接入自定义 OpenAI/Anthropic 模型的本地网关**

以本地回环网关（127.0.0.1:24180）与 Antigravity sidecar 插件形式运行，将 Antigravity 的 Gemini wire 格式翻译为 Anthropic Messages、OpenAI Chat Completions 与 Responses API，使自定义模型出现在模型选择器的 Orchestrator/Executor 插槽及 /swarm 中。支持多账号 ChatGPT OAuth 池轮换与 429 冷却，自动探测本地 Ollama/LM Studio/vLLM/llama.cpp 服务，不修改 Antigravity 二进制，提供 BYOM Studio 四标签面板与 CLI 管理、安装回滚备份。安装采用脚本下载二进制或 Go 1.26+ 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini wire 格式到 Anthropic/OpenAI 协议的本地翻译网关
- 多账号 ChatGPT OAuth 池轮换与实时配额显示
- 自动探测本地 Ollama/LM Studio/vLLM/llama.cpp 并测试工具调用
- 不修改 Antigravity 二进制，uninstall 可回滚全部设置

## 适用场景

- 在 Antigravity 中使用自己的 API key 或本地模型替换/补充原生模型
- 管理多个 ChatGPT 订阅账号的轮换与配额
- 免费档 Antigravity 账号解锁 Orchestrator 插槽

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A local gateway and Antigravity sidecar plugin by minhdevtry that lets you run your own API keys, local LLMs (Ollam
> L33: - Translates Antigravity's Gemini wire format to Anthropic Messages (`/v1/messages` with sliding prompt-cache break

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 149
    line [12, 89, 120, 128, 137]
```

2026-12-02 12 → 2026-12-06 137（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3b0f740f6dba` · [字段定义](../../DATASET.md)*
