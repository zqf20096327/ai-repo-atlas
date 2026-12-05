# alinuo666/ComfyUI-Banzhang-All

⭐ 104 · Python · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/alinuo666/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**ComfyUI 中文插件：低显存跑 MiniMax H3 高清视频生成**

面向 MiniMax H3 视频模型的 ComfyUI 自定义节点包，含 100 个节点，主打三采工作流，可在 6GB 显存 GPU 上生成高清视频。内置多段续写、导演台、AI 制片中枢、钉帧漂移控制、显存管理、深度估计、人脸修复与文本字幕工具。以源码放入 custom_nodes 目录方式安装，需重启 ComfyUI；模型权重与 NVIDIA/Topaz 专有引擎不随仓库分发，需按各自许可获取，缺失时相关节点不生效。仓库采用 GPL-3.0-or-later 许可。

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

- 三采工作流支持 6GB 显存生成高清视频
- 100 个节点，含导演台、多段续写与 AI 制片中枢
- 二采纯 img2img 路线不再装载 15GB Qwen 文本编码器
- ffmpeg 查找统一（系统 PATH/插件自带/自动下载）

## 适用场景

- 低显存显卡上用 ComfyUI 生成 H3 高清视频
- 多段续写制作 MV 或短剧并按节拍排片
- 视频深度估计与人脸修复后处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L127: 一个面向 MiniMax H3 视频模型视频生成的 ComfyUI 中文插件。主打三采工作流，6GB 显存也能跑高清视频。

## 星数曲线

```mermaid
xychart-beta
    title "alinuo666/ComfyUI-Banzhang-All 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 35 --> 110
    line [41, 53, 62, 66, 70, 72, 74, 77, 80, 82, 87, 90, 97, 98, 100, 101, 103, 104]
```

2026-11-12 41 → 2026-12-05 104（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `37489c034499` · [字段定义](../../DATASET.md)*
