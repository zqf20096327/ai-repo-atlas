# wochenlong/lora-scripts-next

⭐ 297 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/wochenlong/lora-scripts-next) · 个人维护 · 中文 README

**面向游戏角色与画风训练的多引擎 LoRA 本地训练工作台**

本地训练工作台，将数据集准备、模型训练与训练过程监控整合在一个界面中。核心机制是通过统一的引擎工作流接入多个训练后端（Kohya、Anima Fast、Musubi、AI Toolkit、DiffSynth-Studio、KohakuMossTrainer、MOSS），按所选模型匹配引擎并给出训练教程；Kohya 以独立环境存放在 extensions/kohya/，主程序更新不覆盖已装引擎。提供 Windows 便携包（含 lite 版，不含 Kohya）与源码运行两种方式，要求 NVIDIA GPU；附带自然语言打标与远程视觉 API/本地小模型支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个界面接入 7 个训练引擎，按模型/引擎矩阵选择后端
- Kohya 独立运行时，主程序更新与引擎安装/修复分离
- 支持 MOSS-Image、Qwen-Image-2.1、Anima、SD 1.5、SDXL、Flux 等模型的 LoRA 训练
- Windows 便携包内置 WD tagger 模型与离线分词器资产

## 适用场景

- 为游戏角色和画风批量准备数据集并训练 LoRA
- 在一张工作台里切换不同训练引擎与模型版本
- 中文打标字典与翻译辅助完成图片标注

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3:  A local training workbench for multiple models and engines
> L21: - **Multi-engine workbench:** Kohya, Anima Fast, Musubi, AI Toolkit, DiffSynth-Studio, and MOSS (`anima_lora`) are 

## 星数曲线

```mermaid
xychart-beta
    title "wochenlong/lora-scripts-next 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 286 --> 298
    line [287, 288, 289, 290, 292, 293, 294, 295, 296, 295, 297, 297]
```

2026-11-24 287 → 2026-12-23 297（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2089f6ca8e61` · [字段定义](../../DATASET.md)*
