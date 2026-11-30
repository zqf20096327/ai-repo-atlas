# emilsvennesson/opencode-websearch

⭐ 75 · TypeScript · MIT · 推送 2026-10-25 · [GitHub](https://github.com/emilsvennesson/opencode-websearch) · 个人维护

**为 OpenCode 提供基于模型服务商内置搜索的网页搜索插件**

OpenCode 插件，为其 `websearch` 工具新增 `native` 后端，调用用户所配模型服务商自带的搜索能力完成网页搜索，无需另接独立搜索服务。返回结果包含标题、URL、发布日期与相关内容摘要。支持 Anthropic、OpenAI/ChatGPT、GitHub Copilot、xAI、Moonshot、Z.ai、DeepSeek 等服务商的搜索 API。通过 `opencode plugin add` 一条命令安装并写入全局配置，默认自动启用；0.7 及以上版本要求 OpenCode V2。搜索默认使用支持搜索的服务商默认模型，而非当前会话模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 OpenCode `websearch` 工具添加 `native` 后端，复用服务商内置搜索，无需独立搜索服务
- 支持 Anthropic、OpenAI、GitHub Copilot、xAI、Moonshot、Z.ai、DeepSeek 等多家搜索 API
- 一条 `opencode plugin add` 命令安装并写入全局配置，默认自动启用
- 搜索结果附带标题、URL、发布日期与摘要

## 适用场景

- 给 OpenCode 编码代理接入网页搜索能力
- 不部署独立搜索服务、直接复用已购服务商的搜索 API
- 将搜索固定在指定或更廉价的模型上运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Web search for OpenCode using your model provider's built-in search. Adds a `native` backend to OpenCode's `websearc
> L22: |Provider|Search|
> L38: opencode plugin add opencode-websearch

## 星数曲线

```mermaid
xychart-beta
    title "emilsvennesson/opencode-websearch 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-30"]
    y-axis "stars" 69 --> 76
    line [70, 71, 72, 73, 74, 70, 73, 74, 75, 75]
```

2026-10-28 70 → 2026-11-30 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1d3f317fa0e2` · [字段定义](../../DATASET.md)*
