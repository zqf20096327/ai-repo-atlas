# Mag1cFall/AIStudio2API

⭐ 1,412 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页转成 OpenAI/Anthropic/Gemini 兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio 网页协议转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent 四套兼容接口。账户经 Playground 或 Build 通道生成，多账户按权益轮询实现高并发；WAA proof 默认由进程内 SpiderMonkey 生成，可切换 Camoufox 后端。提供网页管理界面管理账户、用量与模型目录，支持 TTS、图片与视频生成、Google 搜索工具及函数调用。桌面版覆盖 Windows/macOS/Linux，也可经 Docker 或源码构建运行，使用需登录 Google 账户。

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

- 四套 API 协议：OpenAI Chat/Responses、Anthropic Messages、Gemini GenerateContent
- 多账户轮询与实时模型目录，支持 Free/Pro/Ultra/Plus 权益识别
- SpiderMonkey 与 Camoufox 双 WAA 后端，默认运行时无需启动浏览器
- 支持 TTS、Nano Banana 图片生成、Gemini Omni 视频生成与 Deep Research

## 适用场景

- 把 AI Studio 模型接入 Claude Code、Codex 等 Agent 客户端
- 为 SillyTavern 等前端提供 OpenAI 兼容接口
- 通过网页管理界面集中管理多个 Google 账户的用量与额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  将 Google AI Studio 网页协议转换为 OpenAI、Responses、Anthropic 和 Gemini 兼容 API
> L55: - **四套 API 协议**: OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent；Responses 支持 

## 星数曲线

```mermaid
xychart-beta
    title "Mag1cFall/AIStudio2API 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 821 --> 1465
    line [874, 896, 920, 932, 955, 982, 1003, 1038, 1081, 1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1412]
```

2026-11-12 874 → 2026-12-11 1,412（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `551f07ff2bc8` · [字段定义](../../DATASET.md)*
