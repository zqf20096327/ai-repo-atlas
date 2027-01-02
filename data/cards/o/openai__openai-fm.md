# openai/openai-fm

⭐ 2,952 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/openai/openai-fm) · [官网](https://openai.fm) · 组织维护

**开发者体验 OpenAI 语音 API 的演示应用**

openai.fm 的源码实现：基于 Next.js 的语音演示站点，浏览器提交脚本、音色与可选指令，经官方 Node SDK 的 Realtime WebSocket 客户端调用 gpt-realtime-2.1-mini，返回 24 kHz 单声道 WAV，支持试听、下载与导出六种官方 SDK 语言加 cURL 的代码示例。单文本上限 1,000 UTF-16 码元，录音上限 4 MB、60 秒超时。生成需服务端 API key 且产生 API 费用；可选 Neon 数据库启用短分享链接。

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

- 通过官方 Node SDK 的 OpenAIRealtimeWS 客户端调用 Realtime 语音模型
- 导出 Python/TypeScript/C#/Java/Go/Ruby/cURL 可运行示例
- 可选 Neon Postgres 启用短分享链接，脚本与音色编码在 URL 中
- 内置 lint、typecheck、单测与 Playwright 端到端检查

## 适用场景

- 试用不同音色与说话风格并下载生成的音频
- 复制某一语言的官方 SDK 调用示例代码
- 本地部署一个语音生成演示服务

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: OpenAI.fm is a Next.js demo for trying voices and speaking styles, downloading audio, and exporting code examples.
> L13: - The browser posts a script, voice and optional direction to the local Next.js server. Both text fields accept up 
> L14: - The server sets the session voice and waits for Realtime to confirm it before requesting one reading with the sam

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-fm 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2916 --> 2955
    line [2919, 2921, 2922, 2923, 2926, 2935, 2939, 2940, 2939, 2940, 2941, 2942, 2944, 2945, 2949, 2950, 2952, 2952]
```

2026-12-03 2,919 → 2027-01-02 2,952（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2336bc7f9b54` · [字段定义](../../DATASET.md)*
