# Vinay-Umrethe/heretic

⭐ 1,024 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Vinay-Umrethe/heretic) · [官网](https://heretic-project.org) · 个人维护

**本地对开源 LLM 做免训练行为修改的工具**

Heretic 是一个免训练的语言模型修改工具，用数学技术与对比示例提示、评分器（scorer）组合来调整模型行为，默认执行拒绝抑制/审查移除，另带去 slop、去谄媚、缩短回复等配置。它基于 PyTorch 实现，内含 Optuna 驱动的 TPE 超参优化器与可插拔 modifier（默认 ARA，可选 abliteration）。支持 dense、多模态、MoE 与混合架构模型；处理前自动基准测 batch size，处理后可保存、上传 Hugging Face、对话测试或跑基准。支持可复现模型清单（Grimoire）。1.x 与 2.x 配置文件不兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练修改：以评分器+TPE 优化器引导模型行为，默认移除审查/抑制拒绝
- 可插拔 scorer 与 modifier 插件机制，支持自定义评分器
- 可复现模型清单（reproduce.json）与本地化的 Grimoire 清单收集
- 支持量化（bnb_4bit）以降低处理模型所需 VRAM

## 适用场景

- 在本地显卡上移除开源模型的拒绝行为
- 调整模型回复风格（去谄媚、去 slop、缩短回复等）
- 研究 abliteration 类模型修改技术并复现他人模型

## 场景标签

 · 领域:LLM 工具/模型修改

## 证据(README 行号)

> L29: language models. It does not perform expensive training; rather, it uses
> L100: Heretic steers model behavior by optimizing one or multiple scores. Scores are
> L134: Heretic combines a pluggable modifier (interface in

## 星数曲线

```mermaid
xychart-beta
    title "Vinay-Umrethe/heretic 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 605 --> 1016
    line [639, 678, 821, 885, 953, 982]
```

2026-12-05 639 → 2026-12-12 982（+343）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `effa774d094d` · [字段定义](../../DATASET.md)*
