# gusnion/WaifuStudio

⭐ 156 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gusnion/WaifuStudio) · [官网](https://www.patreon.com/gusnon) · 个人维护

**动漫创作工作室：本地/私有云 GPU 生成图像、角色、音视频**

面向成人创作者的开源动漫内容生成套件，覆盖图像生成、inpaint 蒙版绘制、OC 角色构建、参考图编辑、图生视频、语音与环境音生成、放大与时间线合成导出 MP4。基于 ComfyUI 引擎，支持本地 NVIDIA GPU 或接入 Google Cloud/RunPod/Vast.ai 私有云 GPU；内建 Model Hub 浏览 Civitai 与 Hugging Face 并按 VRAM 兼容性一键安装模型。画廊、角色与数据库全部存于本地 SQLite，无账号与遥测。MIT 许可，不预装第三方模型权重。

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

- 图像/角色/编辑/视频/音频/时间线全流程模块
- 内建 Model Hub：Civitai 与 Hugging Face 搜索、VRAM 徽标、一键安装与分类管理
- 本地优先：SQLite 画廊、无账号、无遥测，数据留在本机
- 双模式运行：本地 NVIDIA GPU 或自接私有云 GPU（支持低 VRAM 与 macOS）

## 适用场景

- 在本地 GPU 上生成动漫图像并管理角色与作品库
- 笔记本或 macOS 通过私有云 GPU 远程运行生成流程
- 从 Civitai/Hugging Face 按显存挑选并安装模型
- 将生成的图像、视频与音频在时间线中合成导出 MP4

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5:  Open-source anime creation studio for images, characters, editing, audio and short video.
> L28: |**Image**|Generate with Anima 2.9B and SDXL / Illustrious / Pony checkpoints, prompt zones with 91k Danbooru tag a
> L37: |**AI Prompt Assistant**|Optional local LLM running on CPU (0 VRAM used) to expand ideas into prompts or describe r

## 星数曲线

```mermaid
xychart-beta
    title "gusnion/WaifuStudio 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 148 --> 157
    line [149, 150, 152, 153, 154, 155, 156]
```

2026-12-18 149 → 2027-01-01 156（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b7413b234d22` · [字段定义](../../DATASET.md)*
