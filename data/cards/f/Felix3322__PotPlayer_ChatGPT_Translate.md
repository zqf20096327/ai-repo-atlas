# Felix3322/PotPlayer_ChatGPT_Translate

⭐ 1,084 · AngelScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Felix3322/PotPlayer_ChatGPT_Translate) · 个人维护 · 中文 README

**PotPlayer 字幕实时翻译插件，接入 OpenAI 兼容 API**

以 AngleScript 编写的 PotPlayer 字幕翻译插件：将字幕文本发送到 OpenAI 兼容的 chat/completions 端点，把翻译结果直接显示在 PotPlayer 中。提供带上下文与不带上下文两种脚本变体，支持自定义 API 地址、无密钥端点、重试、延迟、上下文缓存、小模型提示模式与幻觉输出检查。面向使用 PotPlayer 观看外語视频的用户；普通用户经 Release 安装包安装，源码路径仅供开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OpenAI 兼容 API 接入任意同格式模型，包括本地端点
- 带/不带上下文两种翻译变体，可配置上下文条数与缓存
- 支持 nullkey 无密钥端点、延迟与四级重试策略
- 幻觉长度检查与 DeepSeek thinking 参数支持

## 适用场景

- 看外语视频时实时翻译字幕
- 用本地部署的 OpenAI 兼容模型离线翻译字幕
- 为 DeepSeek 等云端模型配置 thinking 开关

## 场景标签

 · 领域:视频工具/字幕翻译

## 证据(README 行号)

> L25:  A PotPlayer subtitle translation plugin powered by OpenAI-compatible AI APIs.
> L59: It sends subtitle text to an AI model through an OpenAI-compatible API endpoint and returns translated subtitles di
> L66: This project is not limited to OpenAI models. Any model or service that follows a compatible `chat/completions` API

## 星数曲线

```mermaid
xychart-beta
    title "Felix3322/PotPlayer_ChatGPT_Translate 星数(近 17 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30"]
    y-axis "stars" 1068 --> 1086
    line [1070, 1069, 1070, 1071, 1072, 1070, 1073, 1075, 1076, 1077, 1079, 1080, 1081, 1084, 1085, 1084, 1084]
```

2026-10-28 1,070 → 2026-11-30 1,084（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bf0f0ef4d88d` · [字段定义](../../DATASET.md)*
