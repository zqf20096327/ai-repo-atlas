# tin2tin/Pallaidium

⭐ 1,573 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/tin2tin/Pallaidium) · [官网](https://tin2tin.github.io/Pallaidium/) · 个人维护

**集成于 Blender 视频编辑器的生成式 AI 电影制作插件**

以 Blender 插件形式运行在视频序列编辑器（VSE）内，提供文本/图像/视频到图像、视频、音频、音乐、语音、文本的生成能力矩阵，并支持 ControlNet、LoRA、批量转换、渲染队列等。默认在本地运行模型，可选接入 OpenAI /v1 兼容的远程后端（ComfyUI、fal.ai、LocalAI、自定义 URL）。要求 Windows（Linux 有限支持）、Blender 5.2+、CUDA 12.8 的 Nvidia 显卡（6-16 GB VRAM）与 20+ GB 硬盘，首次执行模型需下载 5-30 GB 权重。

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

- 文本/图像/视频到视频、图像、音频、音乐、语音、文本的生成矩阵
- 支持 ControlNet、OpenPose、多 LoRA、批量转换与异步渲染队列
- 默认本地运行模型，可选 OpenAI /v1 兼容远程后端（ComfyUI/fal.ai/LocalAI/自定义）
- 一键安装/卸载 Python 依赖，生成结果自动加入 VSE 时间线

## 适用场景

- 在 Blender 里从歌词或场景描述生成剧本并生成配图、动画与配乐
- 对 VSE 时间线上的素材批量做图像/视频生成与精修
- 把生成任务卸载到远程服务器，Blender 端作为轻客户端使用

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  A free generative AI movie studio integrated into the Blender Video Editor.
> L14: Pallaidium turns that insight into a workflow. Prototype the full production cycle with AI before committing to a s
> L124: Pallaidium runs models **locally** by default. Optionally, it can also drive an

## 星数曲线

```mermaid
xychart-beta
    title "tin2tin/Pallaidium 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1555 --> 1574
    line [1556, 1559, 1558, 1559, 1562, 1563, 1564, 1565, 1566, 1567, 1568, 1569, 1570, 1571, 1572, 1573, 1573]
```

2026-11-18 1,556 → 2026-12-18 1,573（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `15222d1f0560` · [字段定义](../../DATASET.md)*
