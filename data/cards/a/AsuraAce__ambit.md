# AsuraAce/ambit

⭐ 49 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/AsuraAce/ambit) · 个人维护

**本地管理 AI 生成图片的桌面应用：按提示词与模型检索**

面向拥有大量 AI 生成图片的用户，在本地读取 ComfyUI、InvokeAI、A1111、Forge 等工具输出文件中的提示词、模型与工作流元数据，使其可搜索。支持智能集合、模型/LoRA/采样器/seed 等字段过滤、ComfyUI 工作流图查看、重复文件清理与隐私遮蔽。目前处于公开测试阶段，仅提供 Windows 安装包；去重、浏览、搜索均离线运行，可选接入 Gemini API 与 CivitAI 在线解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取图像内嵌提示词、模型、LoRA 与工作流元数据并支持字段级搜索
- 为 ComfyUI 文件绘制完整工作流图，无需启动 ComfyUI
- 本地优先：无账号、无遥测，搜索与浏览离线可用
- 可选 Gemini 动作（提示词建议/分析/变体）与 CivitAI 模型在线解析

## 适用场景

- 在数万张 AI 图片中按提示词、模型或 seed 定位某张图
- 查看一张 ComfyUI 图片的完整生成工作流并复用
- 清理重复图片并整理收藏集合
- 按关键词模糊或隐藏不想被看到的图片

## 场景标签

 · 领域:生成式AI工具/图片管理

## 证据(README 行号)

> L7: Ambit is a free desktop app for people with thousands of AI-generated images.
> L8: It reads the prompts, models and workflows inside your files and makes them searchable, on your own computer.
> L91: |You run a Gemini AI action or verify your key (optional)|The prompt or image for that action, to Google, with your

## 星数曲线

```mermaid
xychart-beta
    title "AsuraAce/ambit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-02"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-12-03 48 → 2027-01-02 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d4db0204e003` · [字段定义](../../DATASET.md)*
