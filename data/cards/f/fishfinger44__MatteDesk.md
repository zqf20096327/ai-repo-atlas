# fishfinger44/MatteDesk

⭐ 60 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**给 VFX 从业者的浏览器内抠像/roto 工具，批量生成 alpha 遮罩**

面向影视合成流程的桌面工具：先修复损坏的底片帧（缺失、曝光跳变、重复帧等，支持 mean/flow/gain 等修复方法），再用文本或点选提示驱动 SAM 3.1 逐帧传播遮罩核心，CoTracker3 笔刷修正、MatAnyone2/VideoMaMa/ViTMatte/LTX-2.5 处理边缘细节，多个对象与对象部件分层计算。导出 EXR/PNG alpha 及 Nuke、After Effects 节点。0.60 版新增 Cleanup 模式，用遮罩驱动视频修复（去除/替换对象）。本地 REST API 与 CLI（tools/md.py）向 AI agent 和脚本开放全部 UI 功能。仅 Windows，本地运行不依赖云端。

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

- SAM 3.1 文本/点选提示逐帧传播遮罩，只需修正坏帧并前后重算
- 多引擎边缘管线：MatAnyone2、VideoMaMa、ViTMatte/BiRefNet、LTX-2.5 Alpha-Gen
- 底片修复链：QA 检测、去闪/去噪、clear plate 对齐、深度图（DepthCrafter）
- 本地 REST API + CLI 完整镜像 UI 功能，供 AI agent 调用

## 适用场景

- 把镜头中的对象抠出并导出 Nuke/After Effects 合成
- 批量修复拍摄素材中损坏、闪烁的底片帧
- 用 Cleanup 模式从视频中移除或替换对象
- 通过 REST API 让脚本/agent 自动化抠像流程

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L9: `SAM3.1` · `CoTracker3` · `MatAnyone2` · `VideoMaMa` · `BiRefNet / ViTMatte` · `Sapiens2` · `LTX 2.5 Alpha Gen` · `C
> L127: - **SAM3.1** finds the object from points or a text prompt in keyframes and propagates the core through the shot; 

## 星数曲线

```mermaid
xychart-beta
    title "fishfinger44/MatteDesk 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 50 --> 61
    line [51, 52, 53, 54, 55, 56, 58, 59, 60, 60]
```

2026-12-02 51 → 2027-01-01 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `27157066edb4` · [字段定义](../../DATASET.md)*
