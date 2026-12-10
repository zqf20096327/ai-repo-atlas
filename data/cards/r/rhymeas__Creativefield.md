# rhymeas/Creativefield

⭐ 81 · TypeScript · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/rhymeas/Creativefield) · [官网](https://www.creativefield.app) · 个人维护

**给创作者的本地开源生成工作室：文字生成视频、图片与 3D**

基于 ComfyUI 的开源创作工作室，覆盖视频、图片、3D 三类生成与 FotoField 照片编辑器。本地模式以 HyperFlow H3 Flash 等模型运行在自有 GPU 上；在线模式通过用户自己的 Comfy API key 在 Comfy Router 上渲染。按功能组织菜单，可将 Comfy 工作流模板转为菜单内的应用。开发与测试环境为 Windows + RTX 4090 + 64 GB 内存，README 明确限制为 Windows 与 NVIDIA。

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

- 视频、图片、3D 与 FotoField 照片编辑一体化工作流
- 本地模式与在线 Comfy Router（用户自有 credits）双路径
- Comfy 工作流可被检查并转换为菜单中的应用
- 单个工具对应单一默认模型，按任务选型

## 适用场景

- 从文字或图片生成视频、关键帧动画与效果片段
- 在本地 GPU 上做图片生成、重光照、放大与抠图
- 把官方 Comfy 模板工作流接入自己的创作菜单
- 用 FotoField 做选区编辑与图层式照片修改

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17:  **A free, open-source creative studio on ComfyUI: video, pictures and 3D from a few words, plus FotoField, an AI p
> L87: **On an RTX 4090, locally.** CreativeField has been developed and tested on a Windows computer with an RTX 4090 and
> L107: |**HyperFlow H3 Flash**|The default for local video: from words, from a picture, between a first and last frame, E

## 星数曲线

```mermaid
xychart-beta
    title "rhymeas/Creativefield 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 14 --> 87
    line [20, 22, 23, 24, 31, 39, 46, 49, 50, 51, 52, 57, 60, 62, 71, 73, 75, 76, 77, 79, 81]
```

2026-11-11 20 → 2026-12-10 81（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `22e94b430ffd` · [字段定义](../../DATASET.md)*
