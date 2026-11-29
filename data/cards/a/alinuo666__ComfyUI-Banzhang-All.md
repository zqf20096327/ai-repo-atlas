# alinuo666/ComfyUI-Banzhang-All

⭐ 97 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/alinuo666/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**ComfyUI 中文插件包：6GB 显存跑 MiniMax H3 高清视频生成**

面向 MiniMax H3 视频模型的 ComfyUI 自定义节点包，主打三采（多阶段采样）工作流，声称 6GB 显存可产出高清视频。内置多段续写、导演台、AI 制片中枢、钉帧漂移控制、显存管理、文本字幕工具、MV 音频波形对齐制作等功能，首发包含 100 个节点。安装方式为将仓库放入 ComfyUI 的 custom_nodes 目录并完全重启；MiniMax H3 权重、NVIDIA VFX/DLSS/Topaz 引擎等不随仓库分发，需按各自许可自行获取，相关节点缺引擎时不生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三采工作流，6GB 显存运行高清视频生成
- 100 个节点：多段续写、导演台、AI 制片中枢、显存管理等
- MV 制作支持 4 段续写与音频波形对齐、按节拍排片
- ffmpeg 查找统一（系统 PATH/插件自带/自动下载）

## 适用场景

- 在低显存显卡上用 ComfyUI 生成 MiniMax H3 视频
- 制作多段连续的短剧或 MV 视频
- 管理视频生成的参考素材与分段文案

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L118: 一个面向 MiniMax H3 视频模型视频生成的 ComfyUI 中文插件。主打三采工作流，6GB 显存也能跑高清视频。
> L120: 内置多段续写、导演台、AI 制片中枢、钉帧漂移控制、显存管理、文本与字幕工具。

## 星数曲线

```mermaid
xychart-beta
    title "alinuo666/ComfyUI-Banzhang-All 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 36 --> 102
    line [41, 53, 62, 66, 70, 72, 74, 77, 80, 82, 87, 90, 97]
```

2026-11-12 41 → 2026-11-29 97（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6c77a0612247` · [字段定义](../../DATASET.md)*
