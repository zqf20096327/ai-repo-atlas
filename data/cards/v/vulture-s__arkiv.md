# vulture-s/arkiv

⭐ 88 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/vulture-s/arkiv) · [官网](https://vulture-s.github.io/arkiv/) · 个人维护 · 中文 README

**给独立摄影师/小剧组的本地媒体资产管理器，AI 语义搜素材**

本地优先的媒体素材管理器，介于素材盘与 DaVinci Resolve 之间：卡片拷贝（多目标并行 + 哈希校验 + ASC MHL v2 清单）、逐片段生成 AI 元数据（Whisper large-v3-turbo 转录、qwen2.5vl 帧视觉标签）、四层反幻觉过滤，并用 ChromaDB 提供中/英/日自然语言语义搜索与 RAG 对话。支持读取 Sony XAVC sidecar、Insta360 360° 素材重投影。提供 Tauri 桌面安装包（macOS Apple Silicon/Windows）、Resolve 插件、REST API 与只读 MCP 服务；Intel Mac 与 Linux 需源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper large-v3-turbo 转录 + 四层反幻觉过滤（VAD→no_speech→空白/重复→LLM 修正）
- 卡拷贝含多目标并行、逐文件哈希校验、ASC MHL v2 清单，不删除源卡
- DaVinci Resolve 插件内搜索、带 clip color 导入、加帧标记；支持 EDL/FCPXML/SRT 导出
- Sony XAVC sidecar 元数据保留与 Insta360 .insv 重投影后索引

## 适用场景

- 片场 DIT 一站式拷贝卡片并生成哈希清单
- 拍摄后用一句话（中/英/日）搜索无对白的 B-roll 素材
- 把素材库元数据直接导入 Resolve 或 FCPX 剪辑流程
- 通过 API/MCP 让脚本或 Claude 查询素材库

## 场景标签

`语义搜索` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L14: arkiv sits between your media drive and DaVinci Resolve: it ingests your footage, attaches AI-generated metadata (t
> L16: Designed for solo DITs and small crews who own their data: local-first, self-hosted, source-available (PolyForm Per

## 星数曲线

```mermaid
xychart-beta
    title "vulture-s/arkiv 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 80 --> 89
    line [81, 82, 84, 85, 86, 87, 88, 88]
```

2026-12-03 81 → 2027-01-01 88（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `07c3278d6cb1` · [字段定义](../../DATASET.md)*
