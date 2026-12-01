# fishfinger44/MatteDesk

⭐ 51 · Python · GPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**给 VFX 抠像师的浏览器端交互抠像/roto 工具，批量生成 alpha matte**

面向影视特效合成的交互式抠像工具：先检测并修复损坏的底片帧（曝光跳变、坏帧、重复帧），再用 SAM3.1 按文本或点选提示在整段镜头中传播对象核心掩码，经 CoTracker3 笔刷修正、MatAnyone2/VideoMaMa 边缘细化、可选 LTX-2.5 生成式 alpha 等阶段，导出 EXR/PNG alpha 及 Nuke (.nk) 与 After Effects 数据。0.60 版新增视频 cleanup（对象移除/替换）。提供 Windows 安装包、REST API 与 CLI 供 AI agent 与管线脚本调用，全部本地运行，无需云端与 LLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- SAM3.1 文本/点选提示生成整镜头掩码，仅人工修正坏帧即前后重算
- 底片检测修复：曝光跳变、位移、重复帧，支持 EXR/PNG/TIFF/DPX/MP4/MOV
- 导出 Nuke 多通道 EXR 与 .nk 节点、After Effects 数据、outputs.json 数据契约
- 本地 REST API + CLI（tools/md.py），AI coding agent 可开镜头、跑阶段、读进度、导出

## 适用场景

- 替代逐帧手动 roto，为合成生成多对象 alpha matte
- 修复损坏底片序列并统一用于下游流程
- 0.60 的 Cleanup 按掩码移除或替换视频中对象
- AI agent 通过 REST API 在夜间队列中批量跑抠像阶段

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L160: ### 🤖 API for AI agents and scripts
> L67: The tool is **generic**: any project, any resolution, EXR / PNG / TIFF / DPX sequences or MP4 / MOV video.

## 星数曲线

```mermaid
xychart-beta
    title "fishfinger44/MatteDesk 星数(近 15 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 27 --> 53
    line [34, 36, 37, 38, 29, 41, 42, 43, 44, 46, 47, 48, 50, 51, 51]
```

2026-10-29 34 → 2026-12-01 51（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a363f6bc2a98` · [字段定义](../../DATASET.md)*
