# ntthanh2603/gemini-web-to-api

⭐ 745 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ntthanh2603/gemini-web-to-api) · 个人维护

**把 Gemini 网页版转为本地 REST API 服务器，免 API key**

用浏览器 Cookie 连接 Gemini 网页界面，在本地启动一个 API 服务器，暴露 OpenAI / Claude / Gemini 三种兼容端点，现有 SDK 可直接对接。支持会话与 Cookie 自动轮换、流式输出、图像/视频/音乐生成、Canvas、工具调用与 JSON 响应格式。通过环境变量配置并发上限、请求间隔与速率限制以降低被上游拦截的概率。项目声明仅供研究与教育用途，非 Google 官方，可能违反其服务条款。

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

- 一个服务器同时提供 OpenAI、Claude、Gemini 三种协议端点
- 基于浏览器 Cookie 认证，自动轮换会话
- 支持图像/视频/音乐生成、Canvas 模型与工具调用桥接
- 提供 Docker、Docker Compose、Go 源码三种运行方式

## 适用场景

- 本地测试 Gemini 集成而无需 API key
- 让现有 OpenAI/Claude SDK 应用接入 Gemini 模型
- 通过 cookie 认证方式开发调用 Gemini 的应用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Transforms Google Gemini web interface into a standardized REST API.
> L34: - ✅ Exposes OpenAI / Claude / Gemini-compatible API endpoints

## 星数曲线

```mermaid
xychart-beta
    title "ntthanh2603/gemini-web-to-api 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 675 --> 751
    line [681, 685, 689, 695, 696, 700, 703, 708, 711, 712, 716, 717, 718, 720, 723, 725, 731, 732, 734, 737, 739, 740, 741, 742, 744, 745]
```

2026-11-24 681 → 2026-12-23 745（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `48b75b33a7d9` · [字段定义](../../DATASET.md)*
