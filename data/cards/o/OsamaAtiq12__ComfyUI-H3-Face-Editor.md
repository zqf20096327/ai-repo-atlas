# OsamaAtiq12/ComfyUI-H3-Face-Editor

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OsamaAtiq12/ComfyUI-H3-Face-Editor) · 组织维护

**为 ComfyUI 用户提供 3D 面部编辑与 MiniMax H3 说话人视频生成节点**

以 ComfyUI 节点与浏览器编辑器两种形式提供的工具：用户加载一张正面照片，在浏览器编辑器中拖拽 3D 头部的眉、眼、唇、下颌等控制点并放置 18 种预设表情到时间轴，加入语音文件后由本地运行的唇形同步网络驱动口型，再经 MiniMax H3 模型生成说话人视频。模型文件约 43 GB 需自行下载放入 ComfyUI 目录；单次生成上限 15 秒，长录音按句间停顿分段后用 H3 Face Join 拼接。代码采用 Apache-2.0 许可，本地运行、不上传数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器 3D 面部编辑器：拖拽控制点、18 种预设表情与时间轴编排
- 语音文件驱动的唇形同步网络，在本地 PC 运行（LibriSpeech dev-clean 训练）
- 两种使用方式：ComfyUI 节点（一次 Run 生成视频）与独立浏览器工具
- 长录音按句间停顿分段生成并以 H3 Face Join 拼接

## 适用场景

- 给一张角色照片配一段语音，生成带表情的说话视频
- 为口播视频逐词安排微笑、眨眼、惊讶等表情
- 在 ComfyUI 工作流中批量生成说话人视频

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L11: - **As a ComfyUI node.** The face goes straight into MiniMax H3. One Run makes the whole video.
> L58: 3. Open the **Talk** tab and press **Add voice file**. The mouth follows your voice on its own. Then type or paste 

## 星数曲线

```mermaid
xychart-beta
    title "OsamaAtiq12/ComfyUI-H3-Face-Editor 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d4223554e774` · [字段定义](../../DATASET.md)*
