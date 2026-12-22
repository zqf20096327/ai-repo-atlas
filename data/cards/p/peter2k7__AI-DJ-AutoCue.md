# peter2k7/AI-DJ-AutoCue

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/peter2k7/AI-DJ-AutoCue) · 个人维护

**为 DJ 软件自动生成 cue 点的桌面 AI 工具**

读取本地音乐文件或文件夹，用 AI 结构模型或 TurboCueNet/频谱引擎分析歌曲段落与过渡，将生成的 cue 点对齐节拍网格并给出置信度，可在 Cue Editor 中人工审核后保存。输出路径包括直接写入 VirtualDJ 数据库、嵌入 Serato 兼容标签、导出 rekordbox XML 与 DJ stems。提供 Windows 多种安装模式与 macOS Apple Silicon 版本，附带试听、撤销/重做、库监控、训练与诊断工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 结构模型检测歌曲段落与 DJ 友好过渡点并写入 VirtualDJ database.xml
- Serato Markers2 标签嵌入 mp3/flac/aiff，支持 rekordbox 5/6/7 XML 导出
- TurboCueNet 提供逐 cue 置信度与低于 65% 的琥珀色高亮
- NVIDIA 走 CUDA，AMD/Intel 走 DirectML，另有 CPU/ONNX 紧凑路径

## 适用场景

- 批量为一整份音乐库自动打 cue 点并人工审核后写入 VirtualDJ
- 导出带热点的 rekordbox XML 或嵌入 Serato 标签供演出准备
- 用双 deck 试听与过渡助手比较两首歌的兼容性

## 场景标签

 · 领域:音乐/DJ 工具

## 证据(README 行号)

> L7: AI DJ Auto-Cue takes a local music file or folder, analyzes each track with an AI structure model or the faster Turb
> L33: - **VirtualDJ Support:** Writes up to 12 cue points and labels directly into `database.xml` (automatically creates 
> L50: - **Serato DJ Pro Support:** Embeds `Serato Markers2` tags with full cue names and RGB colors directly into `.mp3`,

## 星数曲线

```mermaid
xychart-beta
    title "peter2k7/AI-DJ-AutoCue 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ceddfc4542da` · [字段定义](../../DATASET.md)*
