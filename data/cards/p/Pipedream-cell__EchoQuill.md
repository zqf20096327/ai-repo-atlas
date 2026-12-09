# Pipedream-cell/EchoQuill

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Pipedream-cell/EchoQuill) · 个人维护 · 中文 README

**录音转会议纪要与学习笔记的 Agent Skill，附证据溯源**

以 Agent Skill 形式运行于本地 AI 助手内：将录音、字幕或文字稿转为带来源引用的结构化文档（会议纪要、学习笔记、管理简报）。核心机制包括本地 ASR（faster-whisper）、草稿拆分为可审查事实、证据门控渲染（未决事实条目不进入正文）、决策事件时间线追踪。跨会议的 SQLite 存档、说话人分离（ONNX 模型）与二次音频复核均为可选扩展。要求 Python 3.10+ 及可加载本地 Skill 的助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草稿事实级审查与证据门控渲染，未决条目不进入正文
- 决策事件时间线，区分提案、修订与最终批准
- 本地语音识别（faster-whisper），可选说话人分离与 SQLite 项目记忆

## 适用场景

- 把会议录音整理成可对照原文核查的纪要
- 将讲座录音转为带出处引用的学习笔记
- 跨多次会议追踪任务归属与决策变更历史

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: An evidence-grounded Agent Skill for meeting minutes, study notes, and decision tracking.
> L23: It runs as a skill inside your AI assistant. Speech recognition is local, and cross-meeting storage is optional.
> L114: |Local transcription|Uses faster-whisper; the default audio workflow uses a single multilingual `base` pass.|

## 星数曲线

```mermaid
xychart-beta
    title "Pipedream-cell/EchoQuill 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cc013a141679` · [字段定义](../../DATASET.md)*
