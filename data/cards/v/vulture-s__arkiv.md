# vulture-s/arkiv

⭐ 87 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/vulture-s/arkiv) · [官网](https://vulture-s.github.io/arkiv/) · 个人维护 · 中文 README

**本地优先的媒体素材管理器，供 DIT 用 AI 语义搜索素材**

位于媒体硬盘与 DaVinci Resolve 之间的素材管理层：摄取拍摄素材并附加 AI 元数据（Whisper 转写、qwen2.5vl 帧视觉分析、自动标签），支持中/英/日自然语言语义检索与库内 Chat RAG。读取 Sony XAVC sidecar 与 Insta360 全景素材，提供卡片多目标备份、ASC MHL v2 校验清单、Resolve 插件及 EDL/FCPXML 导出。PolyForm Perimeter 许可，可商用；Intel Mac 与 Linux 无预编译安装包，需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper large-v3-turbo 转写加 4 层反幻觉过滤（VAD/no_speech/重复过滤/LLM 校正）
- 读取 Sony XAVC sidecar 元数据与 Insta360/GoPro Max 360 全景重投影索引
- DaVinci Resolve 插件：库内搜索、带剪辑颜色导入、帧标记
- 卡片备份多目标并行拷贝 + 哈希校验 + ASC MHL v2 清单，不删源卡

## 适用场景

- 用自然语言查找大型素材库中的镜头（含无对白的 B-roll）
- 拍摄现场做卡片备份与哈希校验的 DIT 工作流
- 在 Resolve 内检索素材并按评分颜色导入剪辑
- 自托管、数据不出本地的素材库管理

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: arkiv sits between your media drive and DaVinci Resolve: it ingests your footage, attaches AI-generated metadata (t
> L16: Designed for solo DITs and small crews who own their data: local-first, self-hosted, source-available (PolyForm Per
> L7: **Source-available AI metadata layer for DIT workflows — Resolve-native, CJK-first.**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `44ccfe5f8fc4` · [字段定义](../../DATASET.md)*
