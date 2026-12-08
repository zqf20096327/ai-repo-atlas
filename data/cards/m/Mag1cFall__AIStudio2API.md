# Mag1cFall/AIStudio2API

⭐ 1,370 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页反代为 OpenAI/Anthropic/Gemini 兼容 API**

基于 Go 的代理服务，将 Google AI Studio 网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容接口。每个账户经 Playground 或 Build 通道生成，支持多账户轮询与权益识别；WAA proof 默认由进程内 SpiderMonkey 生成，可切换 Camoufox 后端。提供网页管理界面管理账户、用量、日志与模型，另有 Windows/macOS/Linux 桌面版、Release 包、源码构建与 Docker 四种部署方式。使用需登录 Google 账户，Build 通道模型带系统提示词注入且账户曾被上游限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四套 API 协议兼容：OpenAI Chat/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户高并发：识别 Free/Pro/Ultra/Plus 权益，按实时模型目录轮询
- 支持函数调用、TTS、Nano Banana 图片生成、Gemini Omni 视频生成与 Deep Research
- 网页管理界面与桌面版，支持七种界面语言

## 适用场景

- 把 AI Studio 账户的模型接入 OpenAI/Anthropic 兼容客户端使用
- 为 Claude Code、Codex 等 Agent 客户端配置本地 Base URL
- 在 Cherry Studio 等前端中通过本地 API 调用 Gemini 模型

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 747 --> 1408
    line [802, 833, 847, 874, 896, 920, 932, 955, 982, 1003, 1038, 1081, 1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1353]
```

2026-11-08 802 → 2026-12-08 1,353（+551）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ee1d7fe92c6f` · [字段定义](../../DATASET.md)*
