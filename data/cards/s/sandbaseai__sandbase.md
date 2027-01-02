# sandbaseai/sandbase

⭐ 59 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sandbaseai/sandbase) · [官网](https://www.sandbase.ai) · 组织维护 · 中文 README

**一个 API key 接入 8,568 模型与数据 API，构建个人 agent**

SandBase 提供统一 API key 的模型与数据 API 聚合目录（890 个 AI 模型、7,678 个数据 API，来自 1,074 个平台），每日刷新目录快照并提供 Python/TypeScript/Go 三种 SDK。用户可创建在独立沙箱中运行的 agent，agent 默认自带 discover/inspect/run 工具，可检索目录并自行调用模型与 API；agent 遵循 OpenAI Agents API，沙箱兼容 E2B SDK。沙箱、agent 与每日 100 次数据 API 调用免费，其余按量付费。也支持 CLI/MCP 接入编码客户端，或经 new-api/one-api/LiteLLM 网关中转。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API key 覆盖 890 个 AI 模型与 7,678 个数据 API，目录每日刷新
- 一次调用创建个人 agent：独立沙箱 + 自动发现与调用工具，遵循 OpenAI Agents API
- 沙箱兼容官方 E2B SDK；Anthropic Messages 与 Gemini 格式端点均可调用
- 提供 Python/TypeScript/Go SDK 与离线目录检索示例（无需 API key）

## 适用场景

- 在应用中通过统一接口调用 LLM、图像/视频/音频模型与各平台数据 API
- 让 agent 自动检索 API 目录、检查价格与 schema 并代为调用获取结果
- 在 Claude Code、Codex、Cursor 等客户端中通过 CLI/MCP 接入
- 离线浏览目录快照比较模型价格与参数后再决定调用

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  SandBase brings AI models, data APIs and sandboxes together under one API key.
> L99: Create an agent, give it a job, get the answer. Each agent works in its own sandbox, searches the catalog of 8,568 
> L123: Keep the conversation going with `sb.send(reply["session_id"], "...")`. When the agent is ready, deploy it as an H

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/sandbase 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 52
    line [6, 7, 13, 20, 28, 39, 48, 48]
```

2026-11-25 6 → 2027-01-02 48（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `10c5dfa51c3e` · [字段定义](../../DATASET.md)*
