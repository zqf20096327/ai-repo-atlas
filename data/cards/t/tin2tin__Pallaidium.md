# tin2tin/Pallaidium

⭐ 1,569 · Python · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/tin2tin/Pallaidium) · [官网](https://tin2tin.github.io/Pallaidium/) · 个人维护

**集成于 Blender 视频编辑器的生成式 AI 影片工作流插件**

以 Blender 插件形式提供的生成式媒体管线，嵌入视频序列编辑器（VSE）：支持文本/图像/视频到图像、视频、音频、音乐、语音、文本的多模态转换，并可在生成结果上提取字幕、重建剧本形成往返流程。模型默认本地运行，要求 CUDA Nvidia 显卡与 Blender 5.2+；可选连接远程后端（ComfyUI、fal.ai、自定义 OpenAI 兼容服务器），通过 /v1 契约卸载生成任务。Windows 完整支持，Linux 为有限支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/图像/视频到视频、图像、音频、音乐、语音的生成矩阵
- 生成结果自动加入 VSE 时间线，支持批处理与异步渲染队列
- 默认本地运行模型，可选远程后端（ComfyUI/fal.ai/自定义 URL）
- 一键安装/卸载 Python 依赖

## 适用场景

- 在 Blender 里从剧本描述生成画面、配音并剪辑成片
- 批量生成与精修图像和视频片段
- 把生成任务卸载到远程 ComfyUI 服务器或云端模型

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3:  A free generative AI movie studio integrated into the Blender Video Editor.
> L35: |Text to video|Text to image|Text to text|
> L124: Pallaidium runs models **locally** by default. Optionally, it can also drive an

## 星数曲线

```mermaid
xychart-beta
    title "tin2tin/Pallaidium 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1553 --> 1570
    line [1554, 1555, 1556, 1559, 1558, 1559, 1562, 1563, 1564, 1565, 1566, 1567, 1568, 1569, 1569]
```

2026-11-11 1,554 → 2026-12-11 1,569（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5afb25f36c1c` · [字段定义](../../DATASET.md)*
