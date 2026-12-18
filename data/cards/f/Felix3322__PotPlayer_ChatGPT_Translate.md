# Felix3322/PotPlayer_ChatGPT_Translate

⭐ 1,097 · AngelScript · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/Felix3322/PotPlayer_ChatGPT_Translate) · 个人维护 · 中文 README

**给 PotPlayer 用户提供实时 AI 字幕翻译的插件**

以 AngelScript 编写的 PotPlayer 字幕翻译插件，通过 OpenAI 兼容的 chat/completions 接口将字幕文本发送给任意兼容模型，并在播放器内返回译文。提供带上下文（引用此前字幕提升连贯性、延迟与 token 消耗更高）与不带上下文两种脚本变体。配置通过模型名中拼接 API URL、nullkey、重试、延迟、上下文条数、缓存、小模型提示、幻觉长度检查、thinking 开关等参数完成；支持自定义 base URL 与免密钥端点，本地部署示例使用 127.0.0.1:11434。官方推荐通过 release 安装包安装，源码路径仅面向开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入任何 OpenAI 兼容 chat/completions 端点，支持自定义 API Base URL 与免密钥端点
- 带上下文/不带上下文两种脚本变体，可配置上下文条数与缓存模式
- 支持重试、请求延迟、小模型提示模式与译文幻觉长度检查
- 模型名字段内联拼接 endpoint/nullkey/thinking 等参数，含 DeepSeek thinking 开关适配

## 适用场景

- 看外语视频时在 PotPlayer 内实时翻译字幕
- 用本地部署的 OpenAI 兼容模型离线翻译字幕
- 对含梗、代词、文化背景的台词做带上下文翻译

## 场景标签

 · 领域:视频工具/字幕翻译

## 证据(README 行号)

> L57: **PotPlayer_ChatGPT_Translate** is a subtitle translation plugin for PotPlayer.
> L66: This project is not limited to OpenAI models. Any model or service that follows a compatible `chat/completions` API
> L83: - Installer-based automatic setup.

## 星数曲线

```mermaid
xychart-beta
    title "Felix3322/PotPlayer_ChatGPT_Translate 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1079 --> 1098
    line [1080, 1081, 1084, 1085, 1084, 1086, 1089, 1090, 1091, 1093, 1094, 1095, 1097]
```

2026-11-19 1,080 → 2026-12-18 1,097（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dbcaf0669ddc` · [字段定义](../../DATASET.md)*
