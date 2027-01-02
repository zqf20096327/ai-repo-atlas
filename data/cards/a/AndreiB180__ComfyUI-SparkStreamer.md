# AndreiB180/ComfyUI-SparkStreamer

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/AndreiB180/ComfyUI-SparkStreamer) · 个人维护

**ComfyUI 节点：图像+提示词+相机路径生成带立体声视频**

为 ComfyUI 提供一组 SparkStreamer 节点：输入首帧图像、文本提示与相机路径，调用 SparkDiffusion 仓库的推理流程（native 或 vLLM-Omni 后端）加载已发布权重，输出 1344x768、24 fps 带立体声的 .av.mp4 视频。节点本身不实现模型，仅编排输入保存、推理进程启动与输出收集；支持 13 种预设相机运动及自定义矩阵路径，另提供无 ComfyUI 的命令行 runner.py。需要多张大显存 GPU 的机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像+提示词+相机路径生成 24 fps 带立体声视频
- 13 种预设相机运动，可组合或从 .npy/.npz/.json 读取自定义路径
- 支持 native 与 vLLM-Omni 两种推理后端
- 输入编码缓存：同输入换 seed 可跳过编码步骤

## 适用场景

- 在 ComfyUI 中从单张图生成带声音的运镜视频
- 用预设或自定义相机路径控制视频运镜
- 命令行下批量验证 SparkStreamer 推理环境

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L4: streaming audio-video version of MiniMax-H3 33B. You give it a first frame, a text prompt and a
> L7: The nodes do not reimplement the model. They save your inputs in the format the SparkDiffusion
> L22: |SparkStreamer Generate|Image + prompt + camera + seed in; frames (IMAGE), sound (AUDIO), the path of the `.av.mp4`

## 星数曲线

```mermaid
xychart-beta
    title "AndreiB180/ComfyUI-SparkStreamer 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-20 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c28847d98e43` · [字段定义](../../DATASET.md)*
