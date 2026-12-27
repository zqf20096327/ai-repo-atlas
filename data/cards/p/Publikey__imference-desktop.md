# Publikey/imference-desktop

⭐ 17 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Publikey/imference-desktop) · [官网](https://imference.com/desktop) · 组织维护 · 中文 README

**本地/云端一键生成 AI 图像与视频的桌面应用**

基于 Wails v3（Go + React）构建的桌面应用，在自有 GPU 或云端生成图像与视频，同一界面通过开关切换。内置 90 个预调校模型（SDXL、FLUX、Z-Image、Qwen-Image 等），模型自动下载，支持加载本地 .safetensors 检查点与 LoRA、指令式编辑、放大、去背景等工具，画廊记录提示词与参数。本地生成无需账号，云端按量计费；提供安装包，Windows/macOS/Linux 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一键安装，自动配置引擎、检测 GPU 并下载模型权重
- 本地与云端同一界面切换，生成位置由用户决定
- 支持 90 个预调校模型及任意本地 checkpoint 与 LoRA
- 提供 MCP 接口，可由 Claude Desktop、Cursor 等 agent 驱动生成

## 适用场景

- 在自己的 GPU 上免账号生成图像和视频
- 没有 GPU 时通过云端按量生成同一批模型
- 用自然语言指令编辑图片（换天空、去背景、重绘等）
- 让 MCP agent 在对话中直接生成图像

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **AI images and video on your GPU or in the cloud. Same app, one switch.**
> L27: Generate on your own GPU for free, or flip a switch and run the same prompt in
> L87: ## 🎨 90 curated models, ready to run

## 星数曲线

```mermaid
xychart-beta
    title "Publikey/imference-desktop 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-17", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-28 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `faf3f5c4ecf8` · [字段定义](../../DATASET.md)*
