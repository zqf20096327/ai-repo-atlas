# Mag1cFall/AIStudio2API

⭐ 1,256 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页协议反代成 OpenAI/Anthropic/Gemini 兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio 的 Playground 生成与 Build 对话通道转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容接口，供 Claude Code、Codex 等 Agent 客户端与各类前端调用。关键机制：多账户轮询高并发、SpiderMonkey/Camoufox 双 WAA proof 后端、实时模型目录发现与路由、网页管理界面（账户/用量/日志/配置）。限制：需登录 Google 账户，Build 通道上游已停用默认关闭，-build 模型请求带系统提示词注入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四套协议兼容：OpenAI Chat/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户权益识别与轮询，实时模型目录发现（含隐藏模型探测）
- SpiderMonkey（无浏览器）与 Camoufox 双 WAA 后端，反指纹检测
- 支持函数调用、TTS、图片/视频生成、Deep Research、Live WebSocket

## 适用场景

- 给 Claude Code、Codex 等 Agent 客户端接入 AI Studio 模型
- 为 SillyTavern 等前端提供 OpenAI 兼容接口
- 在本地网页界面管理多个 Google 账户的用量与额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  一个基于 Go 的高性能代理服务
> L8:  将 Google AI Studio 网页协议转换为 OpenAI、Responses、Anthropic 和 Gemini 兼容 API
> L51: - **四套 API 协议**: OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent；Responses 支持 

## 星数曲线

```mermaid
xychart-beta
    title "Mag1cFall/AIStudio2API 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 375 --> 1336
    line [525, 552, 583, 605, 653, 455, 802, 833, 847, 874, 896, 920, 932, 955, 982, 1003, 1038, 1081, 1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1256]
```

2026-10-29 525 → 2026-12-01 1,256（+731）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `44e0960c15d6` · [字段定义](../../DATASET.md)*
