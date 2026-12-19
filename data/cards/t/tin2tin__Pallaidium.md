# tin2tin/Pallaidium

⭐ 1,573 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/tin2tin/Pallaidium) · [官网](https://tin2tin.github.io/Pallaidium/) · 个人维护

**集成进 Blender 视频编辑器的生成式 AI 电影制作插件**

以 Blender 插件形式在视频序列编辑器（VSE）中提供文本到视频/图像/语音/音频/音乐、图像与视频互转、ControlNet/OpenPose 控制、LoRA、批量渲染等生成能力，并在时间线上自动加入生成结果；支持脚本→分镜→画面→配音→剪辑及反向提取字幕重建剧本的工作流。默认本地运行模型，可选远程后端（ComfyUI、fal.ai、自定义 OpenAI 兼容服务）。要求 Windows（Linux 有限支持）、Blender 5.2+、CUDA 12.8、6-16 GB 显存及 20+ GB 磁盘。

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

- 在 Blender VSE 内完成文本/图像/视频到多种媒体类型的生成
- 渲染队列、批量转换与任务状态跟踪（PENDING/RUNNING/COMPLETED）
- 默认本地运行，可选远程后端适配器（ComfyUI/fal.ai/自定义 URL）
- 生成结果自动添加到 VSE 时间线

## 适用场景

- 在 Blender 里用 AI 从歌词或场景描述生成短片原型
- 对已有视频片段做图生图、视频转视频等再加工
- 从成片反向提取字幕并重建剧本辅助实拍

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  A free generative AI movie studio integrated into the Blender Video Editor.
> L35: |Text to video|Text to image|Text to text|
> L124: Pallaidium runs models **locally** by default. Optionally, it can also drive an

## 星数曲线

```mermaid
xychart-beta
    title "tin2tin/Pallaidium 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 1555 --> 1574
    line [1556, 1559, 1558, 1559, 1562, 1563, 1564, 1565, 1566, 1567, 1568, 1569, 1570, 1571, 1572, 1573, 1573]
```

2026-11-19 1,556 → 2026-12-19 1,573（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `007386938f0a` · [字段定义](../../DATASET.md)*
