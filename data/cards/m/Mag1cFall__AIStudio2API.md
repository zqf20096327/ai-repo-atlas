# Mag1cFall/AIStudio2API

⭐ 1,526 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页转成 OpenAI/Anthropic/Gemini 兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio（Playground 与 Build 通道）的网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容接口，供 Claude Code、Codex 等 Agent 客户端及 Cherry Studio 等前端接入。关键机制：多账户按权益轮询、双 WAA 后端（默认进程内 SpiderMonkey，可选 Camoufox）生成官方 proof、反指纹固定。提供 Web 管理页与 Windows/macOS/Linux 桌面版；源码构建需 Go、Node.js 与 C/C++ 编译器及预编译静态库。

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

- 四套 API 协议：OpenAI Chat/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户高并发：识别 Free/Pro/Ultra/Plus 权益并轮询或优先复用
- Camoufox 与 SpiderMonkey 双 WAA 后端，默认运行时不启动浏览器
- 支持函数调用、Google 搜索工具、TTS、图片/视频生成与 Live WebSocket

## 适用场景

- 让只支持 OpenAI 接口的客户端调用 AI Studio 中的 Gemini 模型
- 为 Claude Code、Codex 等 Agent 客户端提供本地 API 端点
- 管理多个 Google 账户的用量与请求日志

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
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1064 --> 1568
    line [1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434, 1450, 1461, 1472, 1481, 1483, 1501, 1508, 1513, 1526]
```

2026-11-22 1,106 → 2026-12-21 1,526（+420）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3a3206610881` · [字段定义](../../DATASET.md)*
