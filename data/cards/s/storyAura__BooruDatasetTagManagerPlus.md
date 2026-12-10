# storyAura/BooruDatasetTagManagerPlus

⭐ 32 · C# · MIT · 推送 2026-11-20 · [GitHub](https://github.com/storyAura/BooruDatasetTagManagerPlus) · 个人维护 · 中文 README

**LoRA/角色数据集打标工具：中文界面编辑与 AI 自动打标**

Windows 桌面工具，针对 LoRA / 角色图像数据集的标签编辑：每图配同名 txt 标签文件，加载文件夹即可编辑，支持权重、批量修改与布尔筛选。内置约 10 万通用标签与 33 万角色名的中文搜索；本地 ONNX 模型（WD14/PixAI/CL/OppaiOracle）GPU 或 CPU 推标，图片不出本机；LLM 打标与角色标签审查（最多 4 角色）需配置 OpenAI 兼容端点。Release 包自带 .NET 运行时，另提供命令行批处理与源码构建方式。fork 自 starik222/BooruDatasetTagManager。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX 推标（WD14/PixAI/CL/OppaiOracle），GPU 或 CPU 运行，图片不出本机
- 中文搜索 Danbooru 标签：约 10 万通用标签与 33 万角色名
- AI 角色标签审查：对照标准图删错标补颜色，最多 4 个角色，逐条复核后写入
- 同一 exe 提供无窗口命令行批处理

## 适用场景

- 为 LoRA 训练整理和批量修正图片标签数据集
- 离线用本地模型批量给图片打 booru 标签
- 用中文搜索定位对应的 Danbooru 标签

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: 面向 LoRA / 角色数据集的 Windows 打标工具
> L19: - **Tag 推标**：本地 ONNX 模型（WD14 / PixAI / CL / OppaiOracle），GPU 或 CPU 运行，图片不出本机

## 星数曲线

```mermaid
xychart-beta
    title "storyAura/BooruDatasetTagManagerPlus 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-20", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-10"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-11 26 → 2026-12-10 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `39bb46d033f8` · [字段定义](../../DATASET.md)*
