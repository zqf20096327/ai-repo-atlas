# t0mtaylor/peepshow

⭐ 74 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/t0mtaylor/peepshow) · 个人维护

**把视频/动图抽取为帧+转录，供 LLM CLI '观看'**

peepshow 是一个 Node CLI（npm 安装，要求 Node ≥22），将视频、GIF、APNG、WebP 按场景切换检测抽取为静帧时间线，并提取音轨与转录文本，打包为 JSON 供 LLM CLI 消费。关键机制：ffmpeg 场景检测、感知去重、帧平铺为 contact sheet 以降低视觉 token 开销、本地 whisper.cpp 转录（或可选云端 provider）。内置 95 个 sink 后端（SQL、对象存储、聊天、wiki 等），并为 Claude Code、Gemini CLI、Cursor 等 8+ agent 工具提供原生清单。系统依赖 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景切换检测 + 感知去重 + 运动信号自适应密度抽帧
- 帧平铺 contact sheet 与 --token-budget 控制（示例 40 帧 ≈1,592 vs 49,160 token）
- 本地 whisper.cpp 转录，支持 openai/groq/deepgram/assemblyai/custom 可选
- 95 个内置 sink 后端，通过 stdin JSON 契约分发结果

## 适用场景

- 让 Claude Code 直接分析拖入的 mp4/mov/gif 视频
- 把录像转录与帧存入 Notion/Slack/向量库等下游系统
- 为 agent 编写处理视频输入的规则文件

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L16: > **video → frames → LLM.** Any LLM CLI. Any storage backend. Zero glue code.
> L79: - **Ships native agent manifests for 8+ tools.** Claude Code plugin (`.claude-plugin/`), Cursor (`.cursor/rules/`),
> L112: `peepshow` is a CLI first — anything that can spawn a child process can use it. The intended use cases break down 

## 星数曲线

```mermaid
xychart-beta
    title "t0mtaylor/peepshow 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 69 --> 75
    line [70, 72, 73, 74, 74]
```

2026-11-27 70 → 2026-12-26 74（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f84e510a7a4f` · [字段定义](../../DATASET.md)*
