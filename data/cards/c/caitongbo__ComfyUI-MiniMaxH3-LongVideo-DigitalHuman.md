# caitongbo/ComfyUI-MiniMaxH3-LongVideo-DigitalHuman

⭐ 10 · Python · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/caitongbo/ComfyUI-MiniMaxH3-LongVideo-DigitalHuman) · 个人维护

**ComfyUI 插件：用音频驱动生成数字人口型同步长视频**

以 ComfyUI 工作流形式提供的数字人视频生成插件：输入一段音频与一张参考图像，生成分段口型同步的数字人视频。支持长音频自动切分（最多 20 段，约 4 分 31 秒）、按片段保存 checkpoint 断点续跑、片段预览与最终拼装，拼装阶段增量读取 checkpoint 以降低内存占用。依赖支持 MiniMax H3 原生节点的 ComfyUI 版本、H3 模型权重与 Turbo LoRA，并要求 FFmpeg 与 ComfyUI-VideoHelperSuite。GPL-3.0-only 许可，部分初始代码来自其他仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频+参考图生成分段口型同步长视频（上限约 4 分 31 秒）
- checkpoint 断点续跑、暂停/重试/从选定片段重新生成
- 片段预览与增量拼装以降低长视频内存占用
- 提供工作流 JSON 与 AI 生成的示例素材一键安装脚本

## 适用场景

- 给一段配音配一个数字人形象出长视频
- 长音频分片段生成中断后续跑
- 数字人视频的分段预览与最终拼装导出

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: An audio-driven workflow for digital human lip synchronization and long-form video generation with ComfyUI and MiniM
> L7: Generate digital human videos from **input audio and a reference image**, with support for segmented long-audio gene
> L23: - **Audio-driven lip synchronization:** Generate digital human videos using input audio.

## 星数曲线

```mermaid
xychart-beta
    title "caitongbo/ComfyUI-MiniMaxH3-LongVideo-DigitalHuman 星数(近 3 点)"
    x-axis ["2026-10-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-26 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `faa72e79420f` · [字段定义](../../DATASET.md)*
