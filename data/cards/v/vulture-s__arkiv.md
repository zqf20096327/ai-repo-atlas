# vulture-s/arkiv

⭐ 86 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/vulture-s/arkiv) · [官网](https://vulture-s.github.io/arkiv/) · 个人维护 · 中文 README

**本地优先的媒体素材管理器，AI 语义搜索找镜头**

arkiv 是面向 DIT 工作流的本地素材元数据层：摄取素材后用 Whisper 转录、qwen2.5vl 视觉打标生成元数据，经 ChromaDB 建立中/英/日语义搜索索引；提供 DaVinci Resolve 插件（搜索、带 clip color 导入、帧标记）、EDL/FCPXML 导出、卡片 offload（多目标校验、ASC MHL v2）、REST API 与只读 MCP 服务。支持 Sony XAVC sidecar 与 Insta360/GoPro Max 360 素材重投影。桌面版用 Tauri 打包，另有源码运行方式；Intel Mac 与 Linux 无预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中/英/日语义搜索画面内容与转录，含 Library Chat RAG 助手
- Whisper large-v3-turbo 转录 + 4 层反幻觉防护链
- DaVinci Resolve 插件与 EDL/FCPXML/SRT 导出，ASC MHL v2 offload
- 读取 Sony XAVC sidecar 元数据并重投影 360 素材

## 适用场景

- 单人 DIT 或小团队管理现场素材卡 offload 与备份校验
- 用自然语言在素材库中找特定画面和镜头（含无人声 B-roll）
- 在 DaVinci Resolve 内检索并导入带元数据的片段
- 让 Claude/OpenClaw 通过 MCP 查询素材库

## 场景标签

`RAG` `语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L14: arkiv sits between your media drive and DaVinci Resolve: it ingests your footage, attaches AI-generated metadata (t
> L55: - Whisper large-v3-turbo transcription + a **4-layer anti-hallucination guard** (VAD silence filter → no_speech thr
> L66: - DaVinci Resolve plugin: search, import with clip color, add frame markers

## 星数曲线

```mermaid
xychart-beta
    title "vulture-s/arkiv 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-21"]
    y-axis "stars" 80 --> 87
    line [81, 82, 84, 85, 86, 86]
```

2026-11-22 81 → 2026-12-21 86（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f86c089cd6c1` · [字段定义](../../DATASET.md)*
