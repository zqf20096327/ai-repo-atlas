# OEvortex/llm4free

⭐ 393 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/OEvortex/llm4free) · [官网](https://pypi.org/project/llm4free/) · 个人维护

**将 40+ 逆向第三方 AI 网站后端统一为 OpenAI 兼容接口的 Python 工具包**

Python 包，收集经逆向工程得到的第三方 AI 网站后端，并将其适配到基于 OpenAI SDK 的统一接口：31 个聊天、13 个文生图、14 个 TTS、2 个 STT 提供方及 8 个搜索引擎。统一 Client 提供自动提供方选择、模型解析、实例缓存与故障转移，并附带 FastAPI 服务器（暴露 OpenAI 与 Anthropic 兼容端点）、CLI 和模型注册表。免费提供方无需 API key；README 声明第三方端点可能随时变更或限流，可用性为尽力而为，用户需自行遵守各提供方服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 OpenAI 兼容接口覆盖聊天、图像、语音与搜索
- 统一 Client 提供自动提供方选择、模型解析、缓存与 failover
- FastAPI 服务器暴露 OpenAI /v1 与 Anthropic /v1/messages 端点
- 免费提供方默认无需 API key，需鉴权的提供方默认排除

## 适用场景

- 用一个 Python 包调用多家免费 AI 聊天与生图后端
- 本地起一个 OpenAI 兼容服务器供其他工具接入
- 通过 CLI 做网页搜索、翻译、天气查询
- 程序化枚举可用提供方、模型与语音列表

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: LLM4Free is a Python package that collects **reverse-engineered backends for third-party AI websites** and exposes 
> L36: - **Serving:** a FastAPI server exposing OpenAI- and Anthropic-compatible endpoints

## 星数曲线

```mermaid
xychart-beta
    title "OEvortex/llm4free 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 381 --> 394
    line [383, 382, 383, 384, 385, 386, 387, 388, 389, 390, 391, 393, 393]
```

2026-11-20 383 → 2026-12-19 393（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dc51158f3400` · [字段定义](../../DATASET.md)*
