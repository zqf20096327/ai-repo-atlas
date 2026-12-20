# Mixar-AI/mixar-app

⭐ 671 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Mixar-AI/mixar-app) · [官网](https://www.mixar.app) · 组织维护

**基于 Blender 的 AI 3D 创作桌面应用，内置可驱动场景的对话 Agent**

以 Blender 5.3 定制 fork 形式发布的桌面应用，在保留 Blender 全部原有功能基础上增加：可规划并执行多步场景任务的聊天 Agent（Mixie）、图层式纹理绘制、文本/图像到 3D 网格生成、参考图板场景生成与神经嵌入资产检索。AI 功能依赖 Mixar 托管的闭源后端，需账号登录，也可 BYOK 接入自有 OpenAI/Anthropic 密钥；非 AI 部分无需账号。源码 GPL-3.0，需自行从源码编译构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- AI 聊天 Agent 可规划并执行多步 Blender 场景任务（建模、绘纹理、设材质、修 UV）
- 文本/图像到 3D 网格生成，含重拓扑与自动 UV 展开
- Photoshop 式图层纹理绘制，支持 UDIM、程序化材质与烘焙
- BYOK 模式：使用自有 OpenAI/Anthropic API 密钥接入聊天 Agent

## 适用场景

- 通过对话让 AI 代为完成建模、材质与 UV 修复等 3D 任务
- 用参考图板生成场景并做 360° lookdev
- 在 Blender 中以图层方式绘制和管理纹理材质

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Mixar is an AI-powered 3D content creation tool built as a custom fork of Blender 5.3. It adds an AI chat agent that
> L31: The non-AI parts of the app (Blender features, the layered paint module, file IO, etc.) work without a Mixar accoun
> L225: Mixar source is published under **GPL-3.0-or-later**, the same license family as Blender. Per-file licensing is re

## 星数曲线

```mermaid
xychart-beta
    title "Mixar-AI/mixar-app 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 605 --> 677
    line [611, 613, 614, 616, 618, 621, 627, 631, 640, 641, 643, 644, 645, 644, 653, 655, 657, 658, 661, 664, 665, 668, 669, 671]
```

2026-11-21 611 → 2026-12-20 671（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2317c665aa0c` · [字段定义](../../DATASET.md)*
