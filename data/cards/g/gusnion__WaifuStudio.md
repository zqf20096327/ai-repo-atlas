# gusnion/WaifuStudio

⭐ 152 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gusnion/WaifuStudio) · [官网](https://www.patreon.com/gusnon) · 个人维护 · 中文 README

**动漫创作 AI 工作室：本地/私有云 GPU 生成图、角色、音频与短视频**

面向动漫内容创作者的开源一体化工作台，覆盖图像生成、重绘蒙版、原创角色（OC）制作、参考图编辑、音频与短视频生成、放大与时间线剪辑导出。底层按需启动本地 ComfyUI 引擎，或连接 Google Cloud/RunPod/Vast.ai 等自有云 GPU；画廊、角色与提示词数据全部保存在本机 SQLite，无账号与遥测。内置 Model Hub 可在应用内浏览 Civitai 与 Hugging Face 并按 VRAM 兼容标记一键安装模型；安装器自包含，不预装第三方模型权重，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/角色/编辑/音频/视频/放大/时间线一体化创作流程
- 本地 GPU 或自有云 GPU（GCP/RunPod/Vast.ai/远程 ComfyUI）两种运行模式
- 内置 Model Hub 浏览 Civitai/Hugging Face，带 VRAM 兼容标记与一键安装
- CPU 本地 LLM 提示词助手，0 VRAM 占用；91k Danbooru 标签自动补全

## 适用场景

- 在本机生成动漫图像并管理角色设定与画廊
- 用低配笔记本或 macOS 通过云 GPU 远程出图
- 从生成素材组装音频、视频片段并导出 MP4 短片

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Open-source anime creation studio for images, characters, editing, audio and short video.
> L20: - **Your PC or your own Cloud GPU:** run ComfyUI on demand on your local NVIDIA GPU, or connect your own private GP

## 星数曲线

```mermaid
xychart-beta
    title "gusnion/WaifuStudio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 148 --> 151
    line [149, 150]
```

2026-12-18 149 → 2026-12-19 150（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fac35bf711b8` · [字段定义](../../DATASET.md)*
