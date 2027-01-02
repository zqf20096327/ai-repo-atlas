# Mag1cFall/AIStudio2API

⭐ 1,645 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mag1cFall/AIStudio2API) · 个人维护 · 中文 README

**把 Google AI Studio 网页反代成 OpenAI/Anthropic/Gemini 兼容 API**

基于 Go 的代理服务，将 AI Studio Playground 生成通道与 Build 代码助手对话转换为 OpenAI Chat Completions、Responses、Anthropic Messages、Gemini GenerateContent 四套兼容接口。通过 Camoufox 或进程内 SpiderMonkey 生成官方 WAA proof，支持多账户并发轮询、实时模型目录发现、函数调用、流式输出、TTS/图片/视频生成与文件上传。提供网页管理端与 Windows/macOS/Linux 桌面版、安卓 Termux 运行；Build 通道默认关闭，使用带系统提示词注入的 -build 模型有账户风控风险。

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

- 四套 API 协议兼容：OpenAI、Responses、Anthropic Messages、Gemini
- 多账户高并发，识别 Free/Pro/Ultra/Plus 权益并轮询
- SpiderMonkey 与 Camoufox 双 WAA 后端，含反指纹固定
- 支持 Claude Code、Codex 等客户端的文件读写工具调用与联网搜索

## 适用场景

- 让只支持 OpenAI/Anthropic/Gemini 接口的客户端接入 AI Studio 账户
- 在 Claude Code、Codex 等 Agent 客户端中使用 Google 模型
- 管理多个 Google 账户的请求额度与用量统计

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1253 --> 1666
    line [1287, 1302, 1315, 1330, 1353, 1370, 1412, 1434, 1450, 1461, 1472, 1481, 1483, 1501, 1508, 1513, 1526, 1543, 1558, 1567, 1579, 1587, 1593, 1602, 1626, 1632, 1632]
```

2026-12-03 1,287 → 2027-01-02 1,632（+345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `833680cda236` · [字段定义](../../DATASET.md)*
