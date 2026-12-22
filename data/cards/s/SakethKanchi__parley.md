# SakethKanchi/parley

⭐ 39 · JavaScript · ISC · 推送 2026-12-21 · [GitHub](https://github.com/SakethKanchi/parley) · [官网](https://sakethkanchi.github.io/parley-landing/) · 个人维护

**自托管 Discord 机器人：录音、本地转录并生成结构化会议笔记**

Node.js 编写的自托管 Discord 语音会议机器人：自动加入语音频道按说话人分轨录音，经本地 faster-whisper sidecar 转录成按说话人标注的时间线文稿，再交给可插拔摘要器生成 TL;DR、决策、行动项与发言时长统计，发帖到 Discord 线程。附带本地 Web 管理面板，提供会议浏览、行动项管理、全文检索（SQLite FTS5）与配置界面。音频本地处理后即删除，仅最终文稿文本可选发送给云端摘要器，或用 Ollama 完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按说话人精确归因的本地转录（Discord 分用户音频流，无需 ML 说话人分离）
- 可插拔摘要器：Gemini 默认 / OpenAI 兼容端点 / Ollama 全离线，按服务器切换
- faster-whisper sidecar 自动检测 NVIDIA GPU，批处理推理提升 1.7–2.6x 吞吐
- 内置 Web 面板：会议浏览、行动项、发言时长分析与全文检索

## 适用场景

- 在 Discord 语音会议后自动获得结构化纪要与行动项
- 团队需要会议记录数据不出内网的隐私方案
- 按人追踪跨会议待办任务与发言时长

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3:  Parley records your Discord voice meetings, transcribes them per-speaker on your own machine,
> L28:  A live voice meeting becomes a per-speaker transcript, then structured notes — TL;DR, decisions, action items, tal
> L84: 2. When the meeting ends, the bot leaves immediately and processes in the background (the dashboard shows a **Proce

## 星数曲线

```mermaid
xychart-beta
    title "SakethKanchi/parley 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 35 --> 40
    line [36, 37, 36, 37, 38, 39, 39]
```

2026-11-23 36 → 2026-12-22 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a01439c5463f` · [字段定义](../../DATASET.md)*
