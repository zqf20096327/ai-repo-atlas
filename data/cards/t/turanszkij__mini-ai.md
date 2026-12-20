# turanszkij/mini-ai

⭐ 24 · C++ · 推送 2026-12-17 · [GitHub](https://github.com/turanszkij/mini-ai) · 个人维护

**Windows 本地 AI 生成图形小工具：文生图/图生视频/问答**

用 C++ 与 WinAPI 编写的本地生成任务图形应用，无外部依赖。支持四种模式：文本生成图像（多模型可选）、基于提示词与参考图编辑图像、带参考图的文本问答、文生视频/图生视频。模型在首次使用时联网下载到 models/ 目录，生成结果保存至 output/ 目录。通过 build.bat 从源码构建，需安装 Visual Studio C++ 构建工具。底层使用 stable-diffusion.cpp 与 llama.cpp 等第三方库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本生成图像、图像编辑、文本问答、视频生成四种模式
- 模型首次使用时自动下载至本地 models/ 文件夹
- 无外部依赖，使用 stable-diffusion.cpp 与 llama.cpp 库
- 支持 PNG/JPG/TGA/HEIC/ICO 格式与拖放、种子固定、负向提示词

## 适用场景

- 在本机离线生成图像并导出为图标等多分辨率文件
- 用参考图对当前图像做提示词编辑
- 本地运行视觉问答并附带参考图片

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L2: A tiny graphical application for running simple AI generation tasks locally on your machine.
> L7: - Image generation: You simply type a text and the image will be generated.
> L17: - Ask: enter a text and the AI will answer, also supports reference images

## 星数曲线

```mermaid
xychart-beta
    title "turanszkij/mini-ai 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-21 23 → 2026-12-20 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `74fed895ab80` · [字段定义](../../DATASET.md)*
