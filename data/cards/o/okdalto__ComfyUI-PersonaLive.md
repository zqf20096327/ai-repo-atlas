# okdalto/ComfyUI-PersonaLive

⭐ 145 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/ComfyUI-PersonaLive) · [官网](https://registry.comfy.org/publishers/seonghyeon/nodes/ComfyUI-PersonaLive) · 个人维护

**为 ComfyUI 提供 PersonaLive 人像动画生成节点**

将 PersonaLive 人像动画模型封装为 ComfyUI 自定义节点的插件：输入一张参考人像与一组驱动图片或视频帧，输出生成的动画图像或帧序列，可保存音频。包含 Checkpoint 加载节点（首次运行自动下载约 25 GB 权重）与照片采样节点，提供示例工作流 JSON。运行依赖 PyTorch 2.6+，可选依赖 mediapipe 0.10.30+ 下载人脸关键点模型；降噪步数固定为 4，仅取批量首张参考图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PersonaLive Photo Sampler：以图片或视频帧驱动人像动画生成
- Checkpoint Loader 首次运行自动下载约 25 GB 模型文件
- 提供单图与带音频视频两个示例工作流
- 通过 ComfyUI-Manager 一键安装

## 适用场景

- 在 ComfyUI 中用一张人像照片生成说话或表演动画
- 用驱动视频批量生成人像帧序列并保留音频
- 直播场景下的人像形象驱动（模型论文方向）

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI nodes for PersonaLive: portrait animation driven by an image or a video.
> L64: Output: `generated_image` (IMAGE), one image or a batch of frames.

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/ComfyUI-PersonaLive 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 143 --> 146
    line [144, 145, 145]
```

2026-12-25 144 → 2027-01-01 145（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `23b460bf8547` · [字段定义](../../DATASET.md)*
