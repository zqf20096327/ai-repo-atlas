# openai/openai-fm

⭐ 2,942 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-fm) · [官网](https://openai.fm) · 组织维护

**OpenAI 语音 API 的官方演示站点：试音色与语气并导出代码**

openai.fm 的源码，一个 Next.js Web 演示应用：用户提交脚本、选择音色并附加语气指令，经官方 OpenAI Node SDK 的 Realtime WebSocket 客户端调用 `gpt-realtime-2.1-mini` 模型，返回单声道 24 kHz WAV 供播放与下载。内置代码视图可生成 Python/TypeScript/C#/Java/Go/Ruby/cURL 六种官方 SDK 调用示例。生成音频需服务端 API key 并产生费用；分享短链需可选配置 Neon Postgres；单次生成有 60 秒/4 MB 限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Realtime API 调用 gpt-realtime-2.1-mini 生成 24 kHz WAV 语音
- 代码视图导出六种语言官方 SDK 的可运行调用示例
- 可选 Neon Postgres 存储生成短分享链接
- 生成上限 60 秒或 4 MB PCM 音频

## 适用场景

- 试听不同音色与语气下的语音合成效果
- 复制可运行的 OpenAI 语音 API 集成代码
- 本地部署一个语音生成演示页

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: OpenAI.fm is a Next.js demo for trying voices and speaking styles, downloading audio, and exporting code examples.
> L13: - The browser posts a script, voice and optional direction to the local Next.js server. Both text fields accept up 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-fm 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2915 --> 2944
    line [2918, 2917, 2918, 2919, 2921, 2922, 2923, 2926, 2935, 2939, 2940, 2939, 2940, 2941, 2942]
```

2026-11-25 2,918 → 2026-12-24 2,942（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `abd6aa3c4e4c` · [字段定义](../../DATASET.md)*
