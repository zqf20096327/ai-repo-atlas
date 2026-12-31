# ntthanh2603/gemini-web-to-api

⭐ 762 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ntthanh2603/gemini-web-to-api) · 个人维护

**将 Gemini 网页版转为 OpenAI/Claude/Gemini 兼容的本地 REST API**

用 Go 与 Fiber 实现的本地 API 服务器：凭浏览器 Cookie 连接 Gemini 网页界面，暴露 OpenAI、Claude、Gemini 三种协议的兼容端点，供现有 SDK 直接接入。功能含文本对话、图像输入/生成、视频与音乐生成、Canvas、任务模式与工具调用桥接；自动轮换 Cookie 维持会话，提供并发上限、随机间隔、限流等规避上游封锁的配置。声明仅限研究与教育用途，非商业使用，且与 Google 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个服务器同时暴露 OpenAI / Claude / Gemini 三种协议端点，兼容现有 SDK
- Cookie 自动轮换与会话管理，含并发上限与随机间隔等防封锁配置
- 支持图像生成/输入、视频生成、音乐生成、Canvas 与 Task 模式
- OpenAI tools / Claude tools / Gemini functionDeclarations 经提示桥实现工具调用

## 适用场景

- 本地测试与 Gemini 模型的集成而不申请 API key
- 让基于 OpenAI/Claude SDK 的应用改用 Gemini 网页会话
- 构建依赖 Gemini 最新模型的应用
- 开发基于 Cookie 认证的集成场景

## 场景标签

`图像生成` `视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Transforms Google Gemini web interface into a standardized REST API.
> L34: - ✅ Exposes OpenAI / Claude / Gemini-compatible API endpoints
> L137: - 🌉 **Universal AI Bridge**: One server, three protocols (OpenAI, Claude, Gemini)

## 星数曲线

```mermaid
xychart-beta
    title "ntthanh2603/gemini-web-to-api 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 703 --> 767
    line [708, 711, 712, 716, 717, 718, 720, 723, 725, 731, 732, 734, 737, 739, 740, 741, 742, 744, 745, 750, 751, 752, 753, 760, 762]
```

2026-12-02 708 → 2026-12-31 762（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `dccc5ffe51c5` · [字段定义](../../DATASET.md)*
