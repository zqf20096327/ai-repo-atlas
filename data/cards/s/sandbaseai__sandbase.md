# sandbaseai/sandbase

⭐ 59 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sandbaseai/sandbase) · [官网](https://www.sandbase.ai) · 组织维护 · 中文 README

**一个 API key 接入模型与数据 API 并运行个人 AI agent 的平台 SDK**

SandBase 将 AI 模型、数据 API 与沙箱聚合在单一 API key 下：目录含 8,569 个模型与 API（891 个 AI 模型、7,678 个数据 API，来自 1,074 个平台），每日刷新快照。提供 Python/TypeScript/Go SDK 与 CLI，用户一次调用即可创建在隔离沙箱中运行的 agent，agent 默认带 discover/inspect/run 工具，可自动检索目录、检查模式与价格并调用工具；亦支持 MCP 连接、会话续传、HTTP Service 部署与定时调度。沙箱与 agent 免费，模型与 API 调用按量计费，每组织每日 100 次免费数据 API 调用。需 API key；许可证 Apache-2.0。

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

- 聚合 8,569 个模型与数据 API，目录快照每日刷新
- 一次调用创建个人 agent，自带沙箱与 discover/inspect/run 工具集
- 沙箱兼容 E2B SDK，运行时经 OpenAI Agents API 调用
- 接受 OpenAI、Anthropic Messages、Gemini 三种请求格式

## 适用场景

- 用一个 key 让 agent 自动检索并调用社交、搜索、电商等数据 API
- 在个人应用中按量调用 LLM、图像、视频、音频模型
- 用 CLI 把 Claude Code、Codex、Cursor 等客户端接到模型目录
- 离线浏览目录快照并比较价格而不产生调用费用

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  SandBase brings AI models, data APIs and sandboxes together under one API key.
> L158: |🧰 **A toolkit**|8,569 models and APIs: LLMs, image, video and audio models, plus social, search, SEO, e-commerce 
> L160: |🤖 **A job**|Sessions, HTTP Services and Schedules on the OpenAgentCore runtime, called through the OpenAI Agents 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7c7df9831895` · [字段定义](../../DATASET.md)*
