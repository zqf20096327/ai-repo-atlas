# fishfinger44/MatteDesk

⭐ 60 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/fishfinger44/MatteDesk) · 个人维护

**浏览器交互的 VFX 抠像/逐帧工具，为镜头生成 alpha matte**

面向 VFX 合成流程的交互式抠像工具：先对破损底片帧做一次性修复（坏帧检测、去闪、去噪、对齐、深度图），再经 SAM3.1 选择、多边缘引擎（MatAnyone2/VideoMaMa/ViTMatte/BiRefNet/LTX-2.5）精修、人工逐帧修正与质检，导出 EXR/PNG alpha 及 Nuke、After Effects、Resolve 工程数据。全部本地运行，依赖 ComfyUI 装载模型，提供 REST API 与 CLI 供 AI agent 和脚本调用。仅提供 Windows 安装包。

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

- SAM3.1 文本/点选生成全镜头掩膜，CoTracker3 笔刷修正传播
- 底片修复链：坏帧检测、曝光跳变修复、去闪去噪、辅助底片对齐
- REST API + CLI（tools/md.py）暴露全部 UI 功能给 AI agent
- Environment Doctor 自动检测并一键安装 ComfyUI、节点与模型

## 适用场景

- 替代逐帧手动 roto，为合成镜头抠出多个对象
- 修复破损或曝光跳变的底片帧后统一使用
- 把遮罩与 roto 形状导出到 Nuke/After Effects 工程
- 通过 API 让 AI agent 批量执行抠像流程

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **An interactive tool for cutting objects out of shots – alpha, matte, roto – right in the browser.**
> L9: `SAM3.1` · `CoTracker3` · `MatAnyone2` · `VideoMaMa` · `BiRefNet / ViTMatte` · `Sapiens2` · `LTX 2.5 Alpha Gen` · `C
> L171: ### 🤖 API for AI agents and scripts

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `551915a72e26` · [字段定义](../../DATASET.md)*
