# RedLnx-dev/redlnx

⭐ 102 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/RedLnx-dev/redlnx) · [官网](https://redlnx.dev) · 个人维护

**本地优先的照片工作站：管理、修图并用本地 AI 辅助 RAW 处理**

用 Rust/Tauri/Svelte/wgpu 构建的跨平台照片工作站，覆盖目录管理、RAW 显影与编辑全流程：支持 738 种相机机型的 RAW 解码、Lightroom 目录迁移与同步、地图定位、语义搜索、键盘 culling、打印与多格式导出。AI 部分包括本地模型驱动的主体/天空/人物蒙版、AI 降噪，以及从用户自身修图习惯学习风格的 ALTER-EGO 功能。无账号、无遥测，模型与推理均在本地硬件运行；当前为 0.43.0 公测版，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型一键生成主体/人物/天空/背景蒙版
- ALTER-EGO 从用户自身修图学习并批量套用风格，数据不上传
- 支持 738 个相机型号的 RAW 解码与 Lightroom 目录迁移同步
- wgpu GPU 渲染（DirectX 12/Vulkan/Metal），无 GPU 时走 CPU 路径

## 适用场景

- 在本地电脑上组织、筛选和检索大量照片
- 在不接触云服务的前提下完成 RAW 显影与修图
- 从 Lightroom 迁移现有目录并保持同步
- 让软件学习个人修图风格来批量处理新照片

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L9:  A complete workstation for your photos , free to use and free software.
> L126: Subject, person, sky or background from a local model. Then brush, linear and radial masks to add to them or cut f
> L196: - No account, no telemetry, no upload. Editing, style training and AI run on your hardware.

## 星数曲线

```mermaid
xychart-beta
    title "RedLnx-dev/redlnx 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 110
    line [14, 51, 55, 59, 60, 64, 68, 69, 70, 71, 85, 91, 92, 94, 98, 101, 102, 102]
```

2026-12-09 14 → 2027-01-02 102（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1258780e14a0` · [字段定义](../../DATASET.md)*
