# vulture-s/arkiv

⭐ 87 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/vulture-s/arkiv) · [官网](https://vulture-s.github.io/arkiv/) · 个人维护 · 中文 README

**给影视 DIT 的本地媒体资产管理器：AI 语义搜索素材**

定位在媒体硬盘与 DaVinci Resolve 之间的素材管理层：摄取素材并附加 AI 生成的元数据（Whisper 转录、qwen2.5vl 视觉标签），支持中/英/日自然语言语义检索与 Library Chat（RAG），转录带 4 层抗幻觉过滤。非 AI 功能覆盖卡片多目标拷贝校验、ASC MHL v2 哈希清单、相机报告 CSV、SRT/EDL/FCPXML 导出与 Resolve 内插件。本地方案依赖 FFmpeg 与 Ollama；macOS（Apple Silicon）与 Windows 提供安装包，Linux 与 Intel Mac 需从源码运行。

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

- 语义搜索中/英/日，检索画面内容与转录而非文件名
- Whisper large-v3-turbo 转录 + 4 层抗幻觉防护链
- 读取 Sony XAVC sidecar 与 360 素材（Insta360/GoPro Max）重投影后索引
- DaVinci Resolve 插件内搜索、带片段颜色导入、加帧标记

## 适用场景

- 片场 DIT 多目标备份素材卡并生成 MHL 哈希清单
- 用中文/日文自然语言检索无对白 B-roll 素材
- 把评级与元数据直接送入 DaVinci Resolve 剪辑流程
- 通过 API/MCP 让脚本或 Claude 查询素材库

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Source-available AI metadata layer for DIT workflows — Resolve-native, CJK-first.**
> L14: arkiv sits between your media drive and DaVinci Resolve: it ingests your footage, attaches AI-generated metadata (t
> L16: Designed for solo DITs and small crews who own their data: local-first, self-hosted, source-available (PolyForm Per

## 星数曲线

```mermaid
xychart-beta
    title "vulture-s/arkiv 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 80 --> 88
    line [81, 82, 84, 85, 86, 87, 87]
```

2026-11-27 81 → 2026-12-26 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ba47eccce5cd` · [字段定义](../../DATASET.md)*
