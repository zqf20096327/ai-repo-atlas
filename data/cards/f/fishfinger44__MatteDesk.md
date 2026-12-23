# fishfinger44/MatteDesk

⭐ 59 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**浏览器端 VFX 抠像/ROTO 工具：修复底片并生成逐帧 alpha 遮罩**

面向 VFX 合成流程的交互式抠像工具：先一次性检查并修复受损底片帧（曝光跳变、坏帧、重复帧），再用 SAM 3.1 从文本或点选提示生成整段镜头的对象核心遮罩，经 CoTracker3 笔刷修正、MatAnyone2/VideoMaMa/ViTMatte 等边缘阶段精修，导出 EXR/PNG alpha 与 Nuke .nk 文件。0.60 版增加基于视频修复模型的 Cleanup 模式，可移除或替换对象。模型经 ComfyUI 运行，全部本地执行，UI 之外提供 REST API 与 CLI 供 agent 和脚本调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAM 3.1 文本/点选提示 + CoTracker3 笔刷修正，遮罩整段镜头传播
- 多阶段边缘引擎：MatAnyone2、VideoMaMa、BiRefNet/ViTMatte、LTX-2.5 Alpha-Gen
- 底片修复链：坏帧检测、去闪烁、去噪、清晰板对齐、DepthCrafter 深度图
- 本地 REST API + CLI（tools/md.py），AI agent 可驱动开镜头/跑阶段/导出

## 适用场景

- 为 Nuke / After Effects 合成生成多对象 alpha 遮罩
- 修复受损镜头帧后一次性应用于下游流程
- 通过 AI agent 或管线脚本在夜间队列批量跑抠像阶段
- 从视频中移除或替换对象（Cleanup 模式）

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L127: - **SAM3.1** finds the object from points or a text prompt in keyframes and propagates the core through the shot; 
> L169: Everything the UI does is available over a local REST API and a command line, `tools/md.py` (standard library only

## 星数曲线

```mermaid
xychart-beta
    title "fishfinger44/MatteDesk 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 47 --> 60
    line [48, 50, 51, 52, 53, 54, 55, 56, 58, 59, 59]
```

2026-11-24 48 → 2026-12-23 59（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b6567c41acc` · [字段定义](../../DATASET.md)*
