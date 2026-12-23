# fishfinger44/MatteDesk

⭐ 59 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**浏览器内交互式 VFX 抠像/roto 工具，为镜头生成 alpha matte**

面向 VFX 合成流程的交互式抠像工具：先对镜头做一次性的破损帧检测与修复（曝光跳变、坏帧、重复帧等，多种修复算法），再用 SAM 3.1 从文本或点选生成每帧掩码，CoTracker3 传播笔刷修正，MatAnyone2/VideoMaMa/ViTMatte/LTX-2.5 处理软边缘与发丝细节，最终导出 EXR/PNG alpha 与 Nuke/After Effects 数据。模型经 ComfyUI 本地运行，无需云端；提供 REST API 与 CLI 供 AI agent 或流水线脚本驱动，写操作需显式确认。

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

- SAM 3.1 文本/点选选区 + CoTracker3 笔刷修正传播，整镜头掩码计算
- 破损底片帧检测与一次性修复（mean/flow/gain/keep 方法）
- Cleanup 模式：掩码驱动的视频修复/移除（MiniMax-H3、Wan 2.2 Fun VACE、LTX-2.5）
- 本地 REST API + CLI（tools/md.py），支持 AI agent 驱动流水线

## 适用场景

- 为合成镜头中的多个对象生成 alpha matte，替代逐帧手动 roto
- 批量检测并修复损坏或曝光异常的底片序列
- 通过 API 让流水线脚本或 AI agent 夜间批量跑抠像任务
- 导出多通道 EXR/.nk 到 Nuke 与 After Effects 继续合成

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L9: `SAM3.1` · `CoTracker3` · `MatAnyone2` · `VideoMaMa` · `BiRefNet / ViTMatte` · `Sapiens2` · `LTX 2.5 Alpha Gen` · `C
> L168: ### 🤖 API for AI agents and scripts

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `67495c79ac37` · [字段定义](../../DATASET.md)*
