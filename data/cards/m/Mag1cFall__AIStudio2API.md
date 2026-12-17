# Mag1cFall/AIStudio2API

⭐ 1,483 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页转成 OpenAI/Anthropic/Gemini 兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio（Playground 与 Build）的网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容接口，支持多账户轮询、函数调用、流式输出、TTS、图片与视频生成、Deep Research 等。通过 SpiderMonkey 或 Camoufox 后端生成官方 WAA proof，提供网页管理界面管理账户、用量与配置。提供 Windows/macOS/Linux 桌面版、命令行版与 Docker 部署。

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

- 四套 API 协议兼容：OpenAI Chat/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户高并发，识别 Free/Pro/Ultra/Plus 权益并按实时模型目录轮询
- SpiderMonkey（默认）与 Camoufox 两种 WAA 后端
- 网页管理界面：账户、日志、用量统计、模型目录与在线更新

## 适用场景

- 把 AI Studio 账户接入 Claude Code、Codex 等 Agent 客户端
- 为 SillyTavern 等前端提供 OpenAI 兼容接口
- 在本地统一管理多个 Google 账户的 API 用量与额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  一个基于 Go 的高性能代理服务
> L8:  将 Google AI Studio 网页协议转换为 OpenAI、Responses、Anthropic 和 Gemini 兼容 API
> L55: - **四套 API 协议**: OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent；Responses 支持 

## 星数曲线

```mermaid
xychart-beta
    title "Mag1cFall/AIStudio2API 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 932 --> 1533
    line [982, 1003, 1038, 1081, 1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434, 1450, 1461, 1472, 1481, 1483]
```

2026-11-18 982 → 2026-12-17 1,483（+501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `db6eb754d5a5` · [字段定义](../../DATASET.md)*
