# muyexiuluo/ComfyUI-Muye-nodes

⭐ 104 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/muyexiuluo/ComfyUI-Muye-nodes) · 个人维护 · 中文 README

**面向 ComfyUI 用户的中文实用自定义节点合集**

一组以中文实现的 ComfyUI 自定义节点，覆盖面部处理、图像操作、H3 提示词生成、遮罩编辑、文本操作、文件读写、音频转换与通用工具。面部选择器基于 UniFace（ONNX RetinaFace 与 AgeGender 模型）做人脸检测、性别年龄预测与旋转扶正，模型权重首次运行自动下载；H3 提示词生成节点基于 TextGenerateV2 采样链路输出视频提示词。通过 ComfyUI Manager 或 git clone 到 custom_nodes 目录安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面部选择器：人脸检测、性别/年龄预测、多脸索引与旋转扶正
- H3 提示词生成：基于 TextGenerateV2 采样与 CLIP.tokenize 链路
- 宫格图像拼接支持最多 16 路输入并自动剔除黑图占位帧
- 面部检测权重首次运行自动下载，H3 节点无额外 pip 依赖

## 适用场景

- 在 ComfyUI 工作流中批量选择和处理多张人脸
- 为视频生成工作流编写 H3 提示词
- 对口型/数字人流程中根据音频时长计算 FPS
- 多参考图批量对比时拼宫格总览

## 场景标签

`图像生成` `视频生成` `人脸识别` · 领域:内容生成

## 证据(README 行号)

> L5: 全中文实现的 ComfyUI 实用节点合集：音频、面部、文件、图像、H3 提示词、遮罩、文本、工具。
> L34: 使用 RetinaFace 模型进行人脸检测和 5 点关键点定位，支持多脸分别处理、性别过滤、自动旋转扶正。
> L87: 基于官方 TextGenerateV2 的采样、流式预览和 CLIP.tokenize 链路，把创作蓝图写成完整、可直接生成视频的 H3 提示词。

## 星数曲线

```mermaid
xychart-beta
    title "muyexiuluo/ComfyUI-Muye-nodes 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-30", "2026-12-31"]
    y-axis "stars" 98 --> 105
    line [99, 100, 101, 102, 103, 104, 104]
```

2026-12-02 99 → 2026-12-31 104（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c47a72ac8295` · [字段定义](../../DATASET.md)*
