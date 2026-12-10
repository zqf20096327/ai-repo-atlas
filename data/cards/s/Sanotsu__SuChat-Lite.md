# Sanotsu/SuChat-Lite

⭐ 32 · Dart · 推送 2026-11-21 · [GitHub](https://github.com/Sanotsu/SuChat-Lite) · 个人维护 · 中文 README

**面向个人用户的跨平台 AI 聊天与生活工具应用**

以 Flutter 开发的跨平台应用，核心为统一对话界面的 AI 聊天，通过云端大模型 API 驱动。支持自定义角色提示词、MCP 工具调用（含调用前审批）、SKILL.md 技能包导入、联网搜索、语音合成/图片/视频生成、录音识别与翻译。另集成训练助手、饮食日记、极简记账等扩展功能及新闻热榜、Bangumi、TMDB 等生活娱乐 API 服务。从 Releases 下载安装包即可使用，需用户自备各平台 API Key，密钥经 flutter_secure_storage 加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一对话入口，支持 MCP 工具调用与调用前审批
- 接入 SKILL.md 技能包与工具调用联网搜索
- 内置阿里百炼、智谱、DeepSeek、OpenRouter 等平台并支持自定义 OpenAI 兼容平台
- 集成训练助手、饮食日记、记账等扩展功能与生活娱乐 API 服务

## 适用场景

- 在桌面或手机上通过一个应用进行多平台大模型对话
- 通过 MCP 工具调用与技能包扩展 AI 对话能力
- 用 AI 生成训练计划、记录饮食与记账
- 浏览新闻热榜、查询动漫影视与食品数据

## 场景标签

`聊天机器人` `AI 助手` `语音合成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L6: SuChat 是一个以简洁 AI 聊天为核心，并集成多种生活娱乐工具的跨平台应用，由 Flutter 开发并通过云端大模型 API 驱动：
> L42: - **支持多个 LLM 提供商**
> L151: 大模型 API 调用**只保留其 HTTP API 兼容 openAI CC API 结构的**云平台和对话模型。

## 星数曲线

```mermaid
xychart-beta
    title "Sanotsu/SuChat-Lite 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-03", "2026-12-10"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-11 31 → 2026-12-10 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8543fdcfed61` · [字段定义](../../DATASET.md)*
