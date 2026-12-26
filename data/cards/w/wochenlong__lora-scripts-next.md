# wochenlong/lora-scripts-next

⭐ 303 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/wochenlong/lora-scripts-next) · [官网](https://wochenlong.github.io/lora-scripts-next/) · 个人维护 · 中文 README

**Windows 本地 LoRA 训练桌面应用：一站式数据集与训练管理**

面向 Windows 用户的本地 LoRA 训练器，用自有图片训练角色与画风 LoRA。以桌面应用形式整合多训练引擎（Kohya sd-scripts、Musubi、AI Toolkit、DiffSynth-Studio、KohakuMossTrainer 等），覆盖 WD14 自动打标、自然语言字幕生成、样图采样预览与训练监控。提供安装包、便携包与源码（含 Linux 脚本）三种运行方式；模型权重需单独获取，各模型的硬件要求与可用引擎随版本而异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套界面管理多个训练引擎，含模型/引擎兼容表
- WD14 自动打标与自然语言字幕生成（支持远程视觉 API 与本地 Qwen3.5-2B）
- 训练样图采样、日志与 loss 监控
- 提供便携包更新器与 Kohya 独立环境的修复/迁移流程

## 适用场景

- 用自己的图片在本地训练角色 LoRA
- 训练画风 LoRA 并在新场景上测试效果
- 在 Windows 上为 MOSS-Image 等新模型跑 LoRA 训练
- 批量准备图片数据集并自动生成标注

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Train character and art style LoRAs from your own images. Prepare datasets, auto-tag images with WD14, and monitor t
> L64: ## Supported training engines
> L68: **Kohya · Anima Fast · Musubi · AI Toolkit · DiffSynth-Studio · KohakuMossTrainer**

## 星数曲线

```mermaid
xychart-beta
    title "wochenlong/lora-scripts-next 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 288 --> 304
    line [289, 290, 292, 293, 294, 295, 296, 295, 297, 298, 301, 303]
```

2026-11-27 289 → 2026-12-26 303（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b7bec53daee0` · [字段定义](../../DATASET.md)*
