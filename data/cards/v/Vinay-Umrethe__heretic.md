# Vinay-Umrethe/heretic

⭐ 1,385 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Vinay-Umrethe/heretic) · [官网](https://heretic-project.org) · 个人维护

**免训练修改本地 LLM 行为的工具：去审查、降谄媚等**

通过数学技术而非训练来修改语言模型行为：基于对比示例提示与可配置的 scorer 插件优化模型，默认执行拒绝抑制（去审查），也可降低 slop、幽默、谄媚、调整情感对齐或缩短回复长度。内置 ARA 与 abliteration 两种 modifier，结合 Optuna TPE 超参优化器。支持多数稠密模型、多模态与 MoE 架构，处理后可保存、上传 Hugging Face、测试或跑基准，并支持可复现模型清单（Grimoire）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免训练修改模型行为，默认去审查/拒绝抑制
- scorer 与 modifier 双插件机制，可自定义优化目标
- 支持可复现模型：reproduce.json 清单可自动重建模型
- 支持 bnb_4bit 量化处理以降低 VRAM 需求

## 适用场景

- 在本地游戏 PC 上移除模型的拒绝/审查行为
- 批量调整模型的话风（去 slop、去谄媚、缩短回复）
- 发布附带复现清单的修改版模型到 Hugging Face

## 场景标签

 · 领域:LLM 模型修改工具

## 证据(README 行号)

> L7: ### Training-free language model modification
> L29: language models. It does not perform expensive training; rather, it uses
> L134: Heretic combines a pluggable modifier (interface in

## 星数曲线

```mermaid
xychart-beta
    title "Vinay-Umrethe/heretic 星数(近 26 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 565 --> 1459
    line [639, 678, 821, 885, 953, 982, 1024, 1056, 1078, 1105, 1117, 1140, 1165, 1181, 1209, 1241, 1262, 1277, 1291, 1303, 1311, 1328, 1361, 1372, 1385, 1385]
```

2026-12-05 639 → 2027-01-02 1,385（+746）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ceaa8e6b9312` · [字段定义](../../DATASET.md)*
