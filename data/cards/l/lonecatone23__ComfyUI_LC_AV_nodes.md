# lonecatone23/ComfyUI_LC_AV_nodes

⭐ 24 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_AV_nodes) · 个人维护

**ComfyUI 音视频节点套件：分镜到 AI 电影与音频处理**

为 ComfyUI 提供的 65 个音视频自定义节点，覆盖视频加载/保存/预览、VAE 解码、音频裁剪/EQ/混音/响度均衡、分轨、节拍检测、转 MIDI 等环节，并包含面向 MiniMax H3 的小型 VAE 下载与上采样节点。依赖 ComfyUI 自身环境（torch、numpy），随包安装 pyworld 与 imageio-ffmpeg；LC Foley 节点首次使用时下载约 5.6 GB 模型文件。定位为工具节点包，非 LC123 图像包的分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个节点覆盖视频加载、ffmpeg 编码保存、元数据写入
- 音频链路：裁剪、EQ、混音、LUFS 响度、Demucs 分轨、节拍与转 MIDI
- LC Foley 基于 MMAudio 从提示或视频帧生成同步音效
- fit_to_model 按 MiniMax H3 / Wan 2.2 / LTX 的帧率与长度对齐片段

## 适用场景

- 在 ComfyUI 中从分镜生成角色一致、带配音与口型的 AI 视频
- 为生成的视频做配音混音、响度均衡与音效同步
- 从视频片段中提取符合模型要求的帧率与长度

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Custom nodes for ComfyUI by lonecatone23.
> L30: **Requirements:** ComfyUI’s Python (`torch`, `numpy`), plus **pyworld** (LC Voice Shaper) and **imageio-ffmpeg** (a
> L67: |LC Foley 🔊|`LCFoley`|Sound effects in sync with a video (frames + fps), or from a prompt alone. MMAudio, 44.1 kHz.

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_AV_nodes 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-26 23 → 2027-01-02 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `64596754b616` · [字段定义](../../DATASET.md)*
