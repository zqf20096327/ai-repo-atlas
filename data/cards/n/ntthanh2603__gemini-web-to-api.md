# ntthanh2603/gemini-web-to-api

⭐ 750 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ntthanh2603/gemini-web-to-api) · 个人维护

**将 Gemini 网页版转为 OpenAI/Claude/Gemini 兼容 API 的本地服务器**

用 Go 和 Fiber 实现的本地 API 服务器：以浏览器 Cookie 连接 Gemini 网页版，暴露 OpenAI/Claude/Gemini 三种协议的兼容端点，无需 API key。支持文本对话、图像生成与输入、视频与音乐生成、Canvas 文件读取、工具调用（prompt 桥接）与 JSON 输出清洗。内置 Cookie 自动轮换、并发限制与随机间隔等反封禁机制；token 用量为启发式估算，非计费级。声明仅限研究教育用途，可能违反 Google 服务条款。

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

- 单服务器同时提供 OpenAI/Claude/Gemini 三种兼容协议端点
- Cookie 自动轮换、并发上限与随机间隔降低封禁风险
- 支持图像/视频/音乐生成与 Canvas 内容读取
- 工具调用经 prompt 桥接，支持 agent 应用自带工具

## 适用场景

- 无 API key 时在本地调用 Gemini 模型
- 测试与 Gemini 的应用集成
- 用现有 OpenAI/Claude SDK 接入 Gemini 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Transforms Google Gemini web interface into a standardized REST API.
> L34: - ✅ Exposes OpenAI / Claude / Gemini-compatible API endpoints
> L137: - 🌉 **Universal AI Bridge**: One server, three protocols (OpenAI, Claude, Gemini)

## 星数曲线

```mermaid
xychart-beta
    title "ntthanh2603/gemini-web-to-api 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 679 --> 756
    line [685, 689, 695, 696, 700, 703, 708, 711, 712, 716, 717, 718, 720, 723, 725, 731, 732, 734, 737, 739, 740, 741, 742, 744, 745, 750]
```

2026-11-25 685 → 2026-12-24 750（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9fd93bcade06` · [字段定义](../../DATASET.md)*
