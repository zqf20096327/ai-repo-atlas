# MajoorWaldi/ComfyUI-Majoor-OmniCam

⭐ 102 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MajoorWaldi/ComfyUI-Majoor-OmniCam) · 个人维护

**ComfyUI 相机布局与动画插件：为视频模型编排镜头运动**

一个 ComfyUI 自定义节点集，含 Director、Extractor、Monitor 三个节点：在 3D 视口中摆放相机、建关键帧、绘制运动路径并预览 playblast；Extractor 从参考视频或静帧恢复相机轨迹或 3D 阻塞场景；Monitor 将与模型无关的 MotionScene 编译为各视频模型各自的输入表示（相机嵌入、轨迹 JSON 或参考视频），并带 preflight 校验。支持 ComfyUI Manager 安装，节点标记为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关的 MotionScene 文档一次描述运动，按模型 profile 分别编译
- Director 3D 视口：路径绘制、12 种缓动曲线、79 个离线内置模型资产
- Extractor 支持相机轨迹恢复与静帧场景重建（Depth Mesh/Blockout/Scan）
- Monitor preflight 阻断无法映射的下游连接

## 适用场景

- 为 Wan、LTX、MiniMax Hailuo、Seedance 等视频模型准备相机运动输入
- 从实拍参考镜头提取相机轨迹继续编辑
- 用参考视频方式为不支持相机参数的模型传达运镜

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L33: Video models do not agree on how to be told about motion. One wants camera
> L35: prompt. OmniCam separates the two halves of that problem: you describe the motion
> L36: once, and a compiler translates it per model.

## 星数曲线

```mermaid
xychart-beta
    title "MajoorWaldi/ComfyUI-Majoor-OmniCam 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-25", "2026-12-29"]
    y-axis "stars" 95 --> 103
    line [96, 97, 99, 100, 101, 102, 102]
```

2026-11-30 96 → 2026-12-29 102（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ac64b66547a3` · [字段定义](../../DATASET.md)*
