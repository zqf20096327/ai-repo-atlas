# fishfinger44/MatteDesk

⭐ 53 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**面向 VFX 流程的浏览器内抠像/roto 工具，为 AI agent 提供 REST API**

浏览器交互式工具，用于从镜头中抠出对象并生成 alpha matte：先对输入帧做损坏检测与修复，再通过 SAM 3.1 定位对象、CoTracker3 传播修正，MatAnyone2/VideoMaMa/ViTMatte 等模型计算逐帧遮罩，支持逐帧 QA、A/B 比对与版本管理，导出 EXR/PNG alpha 及 Nuke (.nk) 数据。面向 VFX 合成艺术家，AI agent 可通过本地 REST API 与 CLI（tools/md.py）开镜、跑阶段、导出。运行依赖本地 ComfyUI；提供 Windows 安装包；GPL-3.0。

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

- 多阶段流水线： plates 修复、SAM 3.1 抠像、边缘精修、LTX-2.5 alpha 生成
- 逐帧 QA：时间轴旗标、闪烁图、边缘精度对比，修正作为硬 key 向前后重算
- 0.60 Cleanup：遮罩驱动的视频移除/替换（MiniMax-H3、Wan 2.2 Fun VACE、LTX-2.5）
- 本地 REST API + CLI 供 AI agent 与流水线脚本调用

## 适用场景

- 为合成镜头中多个对象批量生成逐帧 alpha matte
- 修复拍摄素材中的坏帧并统一到修复后的 plate
- 通过自然语言 + 遮罩驱动移除或替换视频中对象
- 让 AI agent 夜间队列跑抠像阶段，艺术家只做审美决策

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L9: `SAM3.1` · `CoTracker3` · `MatAnyone2` · `VideoMaMa` · `BiRefNet / ViTMatte` · `Sapiens2` · `LTX 2.5 Alpha Gen` · `C
> L160: ### 🤖 API for AI agents and scripts

## 星数曲线

```mermaid
xychart-beta
    title "fishfinger44/MatteDesk 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 27 --> 55
    line [29, 41, 42, 43, 44, 46, 47, 48, 50, 51, 52, 53, 53]
```

2026-11-06 29 → 2026-12-06 53（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4d5b2d68f766` · [字段定义](../../DATASET.md)*
