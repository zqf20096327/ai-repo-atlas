# Mag1cFall/AIStudio2API

⭐ 1,434 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页转成 OpenAI/Anthropic/Gemini 兼容 API 的代理服务**

基于 Go 的代理服务，将 Google AI Studio 网页协议（Playground 生成与 Build 对话通道）转换为 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini 四套兼容 API，供 Claude Code、Codex 等 Agent 客户端接入。核心机制：多账户轮询高并发、SpiderMonkey/Camoufox 双 WAA proof 后端反指纹检测、Web 管理页管理账户与用量。限制：需登录 Google 账户，Build 通道默认关闭且曾被谷歌风控。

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
- 多账户轮询，识别 Free/Pro/Ultra/Plus 权益与实时模型目录
- SpiderMonkey 进程内与 Camoufox 两种 WAA 后端，固定 Firefox 指纹
- 支持函数调用、TTS、Nano Banana 图片生成、Gemini Omni 视频生成

## 适用场景

- 给 Claude Code、Codex 等 Agent 客户端提供本地 API 端点
- 在 Cherry Studio 等客户端中通过 OpenAI 兼容接口使用 AI Studio 模型
- 多 Google 账户统一管理额度与请求用量

## 场景标签

`模型网关` `语音合成` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L8:  将 Google AI Studio 网页协议转换为 OpenAI、Responses、Anthropic 和 Gemini 兼容 API
> L55: - **四套 API 协议**: OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 与 Gemini GenerateContent；Responses 支持 

## 星数曲线

```mermaid
xychart-beta
    title "Mag1cFall/AIStudio2API 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 843 --> 1487
    line [896, 920, 932, 955, 982, 1003, 1038, 1081, 1106, 1135, 1165, 1203, 1219, 1226, 1239, 1256, 1277, 1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434]
```

2026-11-13 896 → 2026-12-12 1,434（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c6531bf10507` · [字段定义](../../DATASET.md)*
