# Mag1cFall/AIStudio2API

⭐ 1,579 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页转成 OpenAI/Anthropic/Gemini 兼容 API 的反代服务**

基于 Go 的代理服务，将 Google AI Studio（Playground 与 Build 通道）的网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容 API，供 Claude Code、Codex 等 Agent 客户端和各类客户端接入。通过多账户轮询实现高并发，支持函数调用、流式响应、TTS、图片与视频生成、Deep Research 等；WAA proof 由进程内 SpiderMonkey 或 Camoufox 生成，运行时无需下载浏览器（默认后端）。提供网页管理界面、桌面版、Docker 镜像与在线更新。Build 通道存在上游停用与账户风控风险提示。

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
- 多账户轮询高并发，识别 Free/Pro/Ultra/Plus 权益
- 支持函数调用、Google 搜索工具、TTS、Nano Banana 图片与 Gemini Omni 视频生成
- 网页管理界面与 Windows/macOS/Linux 桌面版，支持一键在线更新

## 适用场景

- 把 AI Studio 账户作为 Base URL 接入 Claude Code、Codex 等 Agent 客户端
- 在 Cherry Studio 等客户端里用 OpenAI 兼容接口调用 Gemini 模型
- 管理多个 Google 账户的请求额度与用量统计
- 调用 TTS、图片生成与 Deep Research 等生成接口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  一个基于 Go 的高性能代理服务
> L8:  将 Google AI Studio 网页协议转换为 OpenAI、Responses、Anthropic 和 Gemini 兼容 API
> L55: - **四套 API 协议**: OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent；Responses 支持 

## 星数曲线

```mermaid
xychart-beta
    title "Mag1cFall/AIStudio2API 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1166 --> 1616
    line [1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434, 1450, 1461, 1472, 1481, 1483, 1501, 1508, 1513, 1526, 1543, 1558, 1567, 1579]
```

2026-11-26 1,203 → 2026-12-25 1,579（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3223b75ee66d` · [字段定义](../../DATASET.md)*
