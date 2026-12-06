# alinuo666/ComfyUI-Banzhang-All

⭐ 106 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/alinuo666/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**面向 MiniMax H3 视频生成的 ComfyUI 中文插件包**

一个 ComfyUI 自定义节点包，围绕 MiniMax H3 视频模型的"三采"工作流组织，支持 6 GB 显存运行高清视频。内置 100 个节点，覆盖多段续写、导演台、AI 制片中枢、钉帧漂移控制、显存管理、人脸修复、多角色替换、深度估计、LoRA 量化加载、文本与字幕工具等。安装方式为放入 ComfyUI custom_nodes 目录并重启；模型权重与专有引擎（NVIDIA VFX/DLSS/Topaz）不随仓库分发，需按各自许可获取，相关节点在缺引擎时不生效。仓库整体采用 GPL-3.0-or-later 许可。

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

- 三采工作流，README 声明 6GB 显存可跑高清视频
- 100 个节点：多段续写、导演台、人脸修复、多角色替换、深度估计等
- SAM3/SAM3.1 人脸检测与追踪缓存、MoGe 法线与 Depth Pro 2 深度节点
- 作者汇总模型网盘（夸克/百度）供直接下载

## 适用场景

- 在 ComfyUI 中用 MiniMax H3 生成分段续写的长视频
- 低显存显卡上做高清视频二采与放大
- MV/短剧制作中按音频节拍排片与逐段预览

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L150: 一个面向 MiniMax H3 视频模型视频生成的 ComfyUI 中文插件。主打三采工作流，6GB 显存也能跑高清视频。
> L152: 内置多段续写、导演台、AI 制片中枢、钉帧漂移控制、显存管理、文本与字幕工具。

## 星数曲线

```mermaid
xychart-beta
    title "alinuo666/ComfyUI-Banzhang-All 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 35 --> 112
    line [41, 53, 62, 66, 70, 72, 74, 77, 80, 82, 87, 90, 97, 98, 100, 101, 103, 104, 106]
```

2026-11-12 41 → 2026-12-06 106（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bcd93d4516e3` · [字段定义](../../DATASET.md)*
