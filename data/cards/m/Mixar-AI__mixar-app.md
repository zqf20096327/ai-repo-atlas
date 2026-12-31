# Mixar-AI/mixar-app

⭐ 682 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Mixar-AI/mixar-app) · [官网](https://www.mixar.app) · 组织维护

**基于 Blender 的 AI 3D 创作应用，供 3D 创作者使用**

Mixar 是 Blender 5.3 的定制 fork，构成桌面应用，在保留 Blender 全部原有功能之上叠加：可规划并执行多步骤场景操作的聊天 agent（Mixie）、Photoshop 式分层纹理绘制、经托管后端的 text-to-3D/image-to-3D 生成、情绪板场景生成与神经嵌入资产检索。AI 功能需注册 mixar.app 账户调用托管后端，也可通过 BYOK 接入自有 OpenAI/Anthropic 密钥；非 AI 部分（Blender 功能、分层绘制、文件 IO）无需账户即可使用。本仓库为桌面端源码，托管后端为闭源服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 内置聊天 agent Mixie，可多步骤操作场景（建模、绘制纹理、修复 UV 等）
- text-to-3D 与 image-to-3D 网格生成，含重拓扑与自动 UV 展开
- Photoshop 式分层纹理绘制（节点材质、遮罩、UDIM、烘焙）
- BYOK：使用自有 OpenAI/Anthropic API 密钥接入聊天 agent

## 适用场景

- 用提示词生成 3D 网格并自动完成重拓扑和 UV
- 在 Blender 内用分层方式绘制和管理纹理
- 通过参考图情绪板生成场景并做 360° lookdev

## 场景标签

 · 领域:3D 内容创作工具

## 证据(README 行号)

> L13: - **AI agent chat** — Mixie, an in-app chat agent that can plan and execute multi-step tasks against your scene: mo
> L15: - **AI 3D generation** — text-to-3D and image-to-3D mesh generation via integrated providers (Hunyuan models and ot
> L5: This repository is the source for the **Mixar desktop app** (the Blender-side client). Mixar's hosted AI backend rem

## 星数曲线

```mermaid
xychart-beta
    title "Mixar-AI/mixar-app 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 626 --> 687
    line [631, 640, 641, 643, 644, 645, 644, 653, 655, 657, 658, 661, 664, 665, 668, 669, 671, 673, 675, 676, 677, 678, 680, 682, 682]
```

2026-12-02 631 → 2026-12-31 682（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3a9c5fa2ab26` · [字段定义](../../DATASET.md)*
