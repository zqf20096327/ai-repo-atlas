# fishfinger44/MatteDesk

⭐ 53 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**给 VFX 艺术家的浏览器交互抠像/roto 工具，自动生成整段 alpha 遮罩**

MatteDesk 是一个在浏览器界面中交互完成抠像、遮罩与 roto 的 Windows 桌面工具：先对损坏的 plate 帧做一次修复（均值/光流/增益等），再用 SAM 3.1、CoTracker3 在关键帧选取对象并对整段镜头计算遮罩，边缘经 MatAnyone2、VideoMaMa、BiRefNet/ViTMatte、LTX-2.5 等阶段精化，逐帧 QA 后只需人工修正坏帧并作为硬 key 前后重算。导出 EXR/PNG alpha 与 Nuke (.nk) 数据。0.60 版新增 Cleanup 视频修补模式。所有模型本地运行，不依赖云端与 LLM；UI 全部功能另以本地 REST API 与 CLI 暴露给 AI agent。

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

- SAM 3.1 文本/点选选对象，CoTracker3 笔刷修正传播到整段镜头
- 四阶段流水线（Select/Edge/Fixes/Export），修复只需标记坏帧并前后重算
- 导出 EXR/PNG alpha、Nuke .nk 与多通道 EXR、outputs.json 数据契约
- 本地 REST API + CLI（tools/md.py），AI agent 可启动阶段与过夜队列

## 适用场景

- 把手工逐帧 roto 换成整段自动遮罩加逐帧人工修正
- 修复损坏/跳曝/重复帧后统一用于下游合成
- 从视频中去掉或替换对象（Cleanup 模式）
- 用脚本或 AI agent 驱动抠像流水线过夜批量处理

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L9: `SAM3.1` · `CoTracker3` · `MatAnyone2` · `VideoMaMa` · `BiRefNet / ViTMatte` · `Sapiens2` · `LTX 2.5 Alpha Gen` · `C
> L168: ### 🤖 API for AI agents and scripts

## 星数曲线

```mermaid
xychart-beta
    title "fishfinger44/MatteDesk 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 41 --> 54
    line [42, 43, 44, 46, 47, 48, 50, 51, 52, 53, 53]
```

2026-11-10 42 → 2026-12-09 53（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ab8abcdf48b9` · [字段定义](../../DATASET.md)*
