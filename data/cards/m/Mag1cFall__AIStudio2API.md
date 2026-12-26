# Mag1cFall/AIStudio2API

⭐ 1,593 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页协议反代成多协议兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio（Playground 与 Build）网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容 API。提供网页管理端与桌面版，支持多账户轮询、实时模型目录发现、函数调用、TTS、图片与视频生成、Deep Research 等能力。通过 SpiderMonkey 或 Camoufox 生成官方 WAA proof，账户经浏览器登录或 Cookie 导入；README 提示 -build 模型存在系统提示词注入与账户风控风险。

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

- 四套 API 协议兼容：OpenAI Chat Completions/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户高并发，按权益与实时模型目录轮询调度
- 双 WAA 后端：进程内 SpiderMonkey 或 Camoufox，无需启动常规浏览器
- 网页管理端支持账户、用量、日志、模型目录与多语言界面

## 适用场景

- 把 AI Studio 账户的模型接入 Claude Code、Codex 等 Agent 客户端
- 为 SillyTavern 等前端提供 OpenAI 兼容接口
- 在本地或 Termux 安卓环境自托管 API 网关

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1183 --> 1623
    line [1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434, 1450, 1461, 1472, 1481, 1483, 1501, 1508, 1513, 1526, 1543, 1558, 1567, 1579, 1587]
```

2026-11-27 1,219 → 2026-12-26 1,587（+368）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `17c57207568a` · [字段定义](../../DATASET.md)*
