# gethnet/litellm-connector-copilot

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/gethnet/litellm-connector-copilot) · 个人维护

**VSCode 扩展：让 Copilot Chat 接入 LiteLLM 代理的模型**

一个 VS Code 扩展，通过 VS Code Language Models provider-group API 把 LiteLLM 代理路由的模型接入 Copilot Chat 的模型选择器。支持配置多个 LiteLLM 后端并按后端分组命名，处理消息格式化、流式输出、工具调用、token 统计与 Anthropic thinking 结构，支持 BYOK 模式下无需 Copilot 订阅登录（含本地/隔离环境）。需 VS Code 1.125+ 与一个已运行的 LiteLLM 代理；部分 Copilot 表面（如 Next Edit Suggestions、部分子代理）仍仅支持 Copilot 模型。从 VS Code Marketplace 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LiteLLM 后端配置，模型按后端命名空间分组显示
- BYOK 模式无需 Copilot 订阅或 GitHub 登录，支持本地/air-gapped 场景
- 支持流式输出、工具调用、视觉模型图像输入与 token 计数
- API key 存于 VS Code 加密 SecretStorage

## 适用场景

- 在 Copilot Chat 中切换使用自有 LiteLLM 代理路由的模型
- 组织在内网防火墙后运行私有 LLM 并接入编辑器
- 无 Copilot 订阅的开发者在 VS Code 中使用 BYOK 模型对话

## 场景标签

 · 领域:开发者工具/模型接入

## 证据(README 行号)

> L25: The LiteLLM Connector unlocks **hundreds of models** from **any provider**—OpenAI, Anthropic, Google, Mistral, loca
> L51: > **No Copilot subscription required.** BYOK models work **without signing into a GitHub account or a Copilot plan*
> L62: > **Configuration flow**: This extension uses VS Code's **Language Models provider-group** flow (VS Code 1.120+) fo

## 星数曲线

```mermaid
xychart-beta
    title "gethnet/litellm-connector-copilot 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ed4aed0b1e5` · [字段定义](../../DATASET.md)*
