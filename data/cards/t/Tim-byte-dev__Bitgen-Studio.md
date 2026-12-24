# Tim-byte-dev/Bitgen-Studio

⭐ 10 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Tim-byte-dev/Bitgen-Studio) · 个人维护

**本地自托管的 AI 电影与设计工作室，全流程离线创作**

一个运行在本机 GPU 上的桌面应用（也可用浏览器访问），整合剧本写作、视频/图像/音乐生成、时间线剪辑、图层图像编辑、CAD 草图与参数化 3D 建模、房间与建筑 Sketcher，以及 Blender、Daz Studio、Unreal Engine 桥接。生成经由 ComfyUI 调用本地模型，数据不离开本机、无账号无云端。提供 Windows/Linux/macOS 一键安装脚本与 GitHub 源码安装两种方式，模型与依赖约需 100 GB 磁盘。当前为公开 beta，编辑器与 Sketcher 等模块自述尚缺真实项目测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 LLM 写剧本，ComfyUI 渲染 MiniMax H3 / LTX / Wan 视频与音频
- 时间线剪辑支持关键帧、调色、多机位，可导出 FCP7 XML / FCPXML / AAF
- 内置约束草图与参数化 3D 体的 CAD，经 OpenCascade 或 Blender 构建，导出 STL/glTF/STEP
- 提供四个安装档位：无 AI 的 Editor 到 20 GB+ 显卡的全功能版

## 适用场景

- 在本地完成从剧本到成片的 AI 电影/音乐视频制作
- 不依赖云服务生成与编辑图像、音乐和语音
- 用 Sketcher 搭建房间场景并生成视频渲染机位
- 与 Blender、Daz Studio、Unreal 工作流衔接

## 场景标签

`图像生成` `视频生成` `AI 写作` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: **A local, self-hosted AI film and design studio.** Write a screenplay with a local LLM, render scenes with MiniMax 
> L46: |🎬 **Films and music videos**|A local LLM writes a screenplay, either a film whose characters speak in their own cl
> L105:  **Editor** (no AI), **Editor + small AI** (6-12 GB graphics card), **Editor + mid-size AI** (12-20 GB) or

## 星数曲线

```mermaid
xychart-beta
    title "Tim-byte-dev/Bitgen-Studio 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-11-08 3 → 2026-12-24 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a920e94a169f` · [字段定义](../../DATASET.md)*
