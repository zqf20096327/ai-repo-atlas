# turanszkij/mini-ai

⭐ 24 · C++ · 推送 2026-12-23 · [GitHub](https://github.com/turanszkij/mini-ai) · 个人维护

**本地运行文生图/问答/视频生成的 Windows 图形应用**

用 C++ 和 WinAPI 编写、无外部依赖的本地 AI 生成应用，提供四种模式：文本生成图像（Z-Image Turbo、Flux 2 Klein、Qwen Image 2.1 等）、基于提示与参考图的图像编辑、支持参考图的文本问答（Qwen 3 VL 等）、文/图生成视频（Minimax H3、LTX 2.5）。首次使用时从网络下载模型到 models/ 文件夹（常为数 GB）。支持复制粘贴、撤销重做、分辨率预设、种子与负面提示文件配置，输出保存至 output/ 目录。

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

- 图像生成/编辑、文本问答、视频生成四种模式
- 模型在本地运行，首次使用时自动下载到 models/ 文件夹
- C++ 和 WinAPI 实现，无外部依赖
- 支持 PNG/JPG/TGA/HEIC/ICO 格式与种子、负面提示配置文件

## 适用场景

- 在本地机器上离线生成图像和视频
- 用带参考图像的方式编辑当前图片
- 向本地视觉语言模型提问并附参考图

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L2: A tiny graphical application for running simple AI generation tasks locally on your machine.
> L7: - Image generation: You simply type a text and the image will be generated.
> L18: - Ask: enter a text and the AI will answer, also supports reference images

## 星数曲线

```mermaid
xychart-beta
    title "turanszkij/mini-ai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1e79f09bd96f` · [字段定义](../../DATASET.md)*
