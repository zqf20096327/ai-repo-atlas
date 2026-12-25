# M-Jigar/SAM3D-HMR-App

⭐ 12 · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/M-Jigar/SAM3D-HMR-App) · 个人维护

**给 3D 艺术家的 Windows 桌面应用：单图生成绑定姿态人体网格**

基于 Meta SAM3D Body 封装的 Windows 桌面应用，从含人物的图片生成带 127 关节 MHR 绑定、网格与标定相机的人体结果，可导出 GLB/Blender/Cinema 4D，或将姿态迁移到 Daz Studio 6 的 Genesis 8/8.1/9 骨架。一键 Auto Setup 自动下载模型与 PyTorch（约 10 GB），完全本地运行于 NVIDIA GPU。付费买断制，exe 未签名可能触发 SmartScreen 拦截；单图仅支持单人，输出为无纹理无衣发的素模。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 Auto Setup 打包 Python 与模型配置，无需手动装 Python/Node.js
- 直接导出到 Blender 4.2+/C4D 2023+，或姿态迁移至 Daz Studio 6 的 Genesis 8/8.1/9
- 本地运行，无 AI 点数或订阅，一次性购买
- 输出 127 关节 MHR 绑定、姿态校正 shape keys 与标定相机

## 适用场景

- 从参考图快速生成摆好姿势的人体模型用于概念设计
- 把照片中的人物姿态迁移到 Daz Studio 的 Genesis 角色上
- 为渲染场景快速生成远处或次要人物的姿态网格

## 场景标签

 · 领域:3D/艺术创作工具

## 证据(README 行号)

> L19:  A Windows dekstop app/wrapper based on Meta's SAM3D Body for image to 3D posed human mesh. Ideal for fast concept 
> L79: - No AI credits or subscription hassle, only a one-time purchase fee.

## 星数曲线

```mermaid
xychart-beta
    title "M-Jigar/SAM3D-HMR-App 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 13
    line [3, 7, 9, 10, 12, 12]
```

2026-12-17 3 → 2026-12-25 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1af834f1bd1e` · [字段定义](../../DATASET.md)*
