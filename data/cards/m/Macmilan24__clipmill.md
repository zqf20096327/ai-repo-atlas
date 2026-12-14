# Macmilan24/clipmill

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/Macmilan24/clipmill) · [官网](https://clipmill.tech) · 个人维护

**本地运行的视频切片工作室：长视频转短片段**

ClipMill 是一个本地优先的桌面视频剪辑工具，将长录音转为短片段：本地 Qwen 模型提出并复核精彩时刻（macOS 经 MLX，Linux/Windows 经 llama.cpp），本地语音模型生成带时间戳的转写，用户审阅候选片段并编辑裁剪、字幕、画面与音频后导出成品。分析默认本地运行；可选云端编辑路线需每次显式同意，且仅发送转写上下文。安装包支持 macOS 14+/Apple silicon、64 位 Linux 与 Windows（beta）；发布功能仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Qwen 模型提出并复核片段候选，MLX/llama.cpp 双后端
- 本地语音模型生成时间戳转写，分析可离线进行
- Local Lock 徽章报告应用发起的网络操作
- CLI 与 MCP 客户端支持从其他工具分析、搜索和导出

## 适用场景

- 把本地播客/访谈录像切成短视频片段
- 导出带内嵌字幕与 SRT/VTT 字幕文件的成片
- 网络受限环境下离线完成视频分析与剪辑

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A local-first video clipping studio.** Turn long recordings into short clips:
> L10: Qwen model proposes and reviews moments: through MLX on Apple silicon, and
> L101: The desktop application uses Tauri and React, a Rust daemon owns project state

## 星数曲线

```mermaid
xychart-beta
    title "Macmilan24/clipmill 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-14"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-14 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `edd760d62492` · [字段定义](../../DATASET.md)*
