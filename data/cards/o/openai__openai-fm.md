# openai/openai-fm

⭐ 2,941 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-fm) · [官网](https://openai.fm) · 组织维护

**给开发者演示 OpenAI 语音 API 的 Next.js 语音试听工具**

openai.fm 的官方演示应用：基于 Next.js 构建，用户在浏览器输入脚本、选择音色并附加语气指令，服务器经官方 Node SDK 的 OpenAIRealtimeWS 客户端连接 Realtime API（gpt-realtime-2.1-mini），生成单声道 24 kHz WAV 供播放与下载。代码视图可导出 Python/TypeScript/C#/Java/Go/Ruby/cURL 示例；无凭据也可浏览音色与预设，播放与下载需服务端 API key 并产生费用；可选配置 Neon 数据库启用短分享链接。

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

- 通过官方 Node SDK 调用 Realtime API 生成 24 kHz WAV 音频
- 支持导出 6 种语言的官方 SDK 代码示例与 cURL 调用
- 无需数据库即可运行，可选 Neon 实现短分享链接
- 提供 lint/typecheck/单元与 Playwright 测试的本地检查流程

## 适用场景

- 试用不同音色与语气指令的语音合成效果
- 获取接入语音 API 的多语言代码示例
- 部署一个受控的公开语音生成演示页

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: OpenAI.fm is a Next.js demo for trying voices and speaking styles, downloading audio, and exporting code examples.
> L13: - The browser posts a script, voice and optional direction to the local Next.js server. Both text fields accept up 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-fm 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2915 --> 2943
    line [2918, 2917, 2918, 2919, 2921, 2922, 2923, 2926, 2935, 2939, 2940, 2939, 2940, 2941]
```

2026-11-24 2,918 → 2026-12-23 2,941（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1910aaeafa05` · [字段定义](../../DATASET.md)*
