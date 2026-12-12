# voidash/ComfyUI-talkinghead

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/voidash/ComfyUI-talkinghead) · 个人维护

**ComfyUI 节点包：单张肖像+音频生成口型同步说话视频**

将 talkinghead 打包为 ComfyUI 的五个节点（Load Avatar、Speak 等），输入肖像图与语音录制，输出 25 fps 的说话头像视频 MP4。安装方式是 git clone 到 custom_nodes 并用 uv 安装 requirements，首次渲染从 Hugging Face 下载约 173 MB 模型文件。提供渲染器选择（auto/realtime/full）、情绪、头部动作幅度、手势与种子等控制参数，可对接 VideoHelperSuite 导出。限制：不支持实时流式播放，需正面无遮挡闭嘴肖像，10 秒 962×1280 片段的帧输出约需 3.7 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

-  Load Image → Load Avatar → Speak → Save Video 五节点工作流
- realtime 渲染器在 M3/M4 Pro Mac 与支持 TensorRT 的 NVIDIA GPU 上以 25 fps 为目标
- 情绪（8 种命名选项）、头部动作、手势、种子等参数控制
- 输出 CPU float32 RGB 帧或直接保存 MP4

## 适用场景

- 给一张肖像照配上一段录音生成说话视频
- 在 ComfyUI 工作流中批量合成数字人视频
- 在 Apple silicon Mac 上本地实时预览口型动画

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Turn a portrait and a speech recording into a 25 fps talking-avatar video. Connect **Load Image → talkinghead Load A
> L76: The real-time renderer targets 25 fps on M3/M4 Pro Macs and recent NVIDIA GPUs with TensorRT. Actual speed depends 

## 星数曲线

```mermaid
xychart-beta
    title "voidash/ComfyUI-talkinghead 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0563980f1af2` · [字段定义](../../DATASET.md)*
