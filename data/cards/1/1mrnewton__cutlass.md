# 1mrnewton/cutlass

⭐ 87 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/1mrnewton/cutlass) · [官网](https://cutlass.sh) · 个人维护 · 中文 README

**Rust 编写的跨平台时间线视频剪辑器，内置对话式剪辑助手**

Cutlass 是一个时间线视频编辑器，支持轨道剪辑、速度曲线、调色、LUT、特效转场、绿幕抠像、字幕导出 SRT 等功能，提供 macOS/Windows/Linux 安装包。编解码器（H.264、HEVC、AV1、ProRes 等）以 Rust 实现于本仓库，不捆绑 FFmpeg。内置助手通过本地模型运行时（Ollama、llama.cpp server、LM Studio）驱动时间线编辑，每次改动可一步撤销，并可作为 MCP server 供外部 agent 操作项目。语音降噪、生成式工具、MKV/WebM 支持等尚未实现。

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

- 助手用本地模型运行时（Ollama/llama.cpp/LM Studio）在时间线上执行剪辑，每轮改动一步撤销
- cutlass mcp 命令以 MCP server 形式让 Claude 等 MCP 客户端读取和编辑项目
- 编解码器以 Rust 自研于 crates/codecs 与 crates/containers，不捆绑 FFmpeg
- 图片工具（稳定、降噪、光流慢动作、补光）在本地运行，不上传素材

## 适用场景

- 在本地离线环境下剪视频并导出 MP4/MOV
- 用自然语言描述剪辑意图，由助手生成时间线后手动调整
- 让外部 MCP 客户端程序化读取和编辑项目文件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L22: Cutlass is a timeline video editor. Bring in footage, sound and pictures, cut them on tracks, add text, effects and
> L66: - **It runs on your machine.** The assistant talks to a model runner on your own computer, such as Ollama, the llam

## 星数曲线

```mermaid
xychart-beta
    title "1mrnewton/cutlass 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 85 --> 88
    line [86, 87, 87]
```

2026-11-30 86 → 2026-12-04 87（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `68597610e2ce` · [字段定义](../../DATASET.md)*
