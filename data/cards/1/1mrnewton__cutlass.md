# 1mrnewton/cutlass

⭐ 103 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/1mrnewton/cutlass) · [官网](https://cutlass.sh) · 个人维护

**开源时间线视频编辑器：可用自然语言助手驱动剪辑**

以 Rust 编写的时间线视频编辑器，覆盖轨道剪辑、变速/关键帧、调色、200 种效果与 180 种转场、字幕与贴纸、导出等，支持 macOS/Windows/Linux 及移动端。编解码器（H.264、HEVC、AV1、ProRes 等）以 Rust 自研于仓库内，不打包 FFmpeg。内置可对话的剪辑助手，通过本机模型运行器（Ollama、llama.cpp server、LM Studio）驱动，改动可逐步撤销；并经 `cutlass mcp` 以 MCP 暴露编辑工具供外部 agent 调用。机器学习工具在本机运行，不上传素材。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 剪辑助手在本机模型运行器上运行，提示词不出本机
- `cutlass mcp` 经 stdio 提供 MCP 工具，Claude 等 MCP 客户端可列出/打开/编辑项目
- H.264、HEVC、AV1、ProRes 等编解码器为仓库内 Rust 实现，不打包 FFmpeg
- 助手可截取指定时间帧自查排版与效果，并内置 captions 等技能

## 适用场景

- 用自然语言描述剪辑意图，让助手在时间线上完成操作
- 离线/本地环境下完成视频剪辑、调色、字幕与导出
- 让外部 MCP 客户端批量创建和编辑 Cutlass 项目

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L22: Cutlass is a timeline video editor. Bring in footage, sound and pictures, cut them on tracks, add text, effects and
> L68: - **It runs on your machine.** The assistant talks to a model runner on your own computer, such as Ollama, the llam

## 星数曲线

```mermaid
xychart-beta
    title "1mrnewton/cutlass 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 85 --> 104
    line [86, 87, 88, 89, 91, 94, 95, 96, 98, 100, 102, 103]
```

2026-11-30 86 → 2026-12-17 103（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c221503fbd8e` · [字段定义](../../DATASET.md)*
