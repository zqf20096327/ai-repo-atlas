# 2389-research/simmer

⭐ 16 · MIT · 推送 2026-11-02 · [GitHub](https://github.com/2389-research/simmer) · [官网](https://2389.ai/research/products/simmer/) · 组织维护

**Claude Code 插件：多轮判官迭代改进你的代码/文本工件**

以 Claude Code 插件形式提供的迭代式工件改进工具：每轮由生成器按 ASI（最高杠杆修正）产出改进版本，判官按 2-3 条质量标准打分 1-10；复杂任务升级为三人判官团，判官先读取评估脚本、ground truth 与配置再评分。支持单文件与工作区两种模式，工作区迭代以 git commit 跟踪，reflect 子技能保留历史最优候选，默认每批 3 轮、可指定轮数或提前停止。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个子技能构成 Setup→Generator→Judge→Reflect 的迭代循环
- 判官团按具体问题动态构建，先调查（读评估脚本/ground truth）再打分
- 三种评估模式：仅判官打分、可运行脚本、混合
- 回归安全机制：始终保留最高分候选于 result.md

## 适用场景

- 多轮迭代打磨 prompt 与指令文本
- 优化 pipeline/配置并配合评估脚本自动打分
- 改进 API 设计或规格文档
- 工作区多文件改动按 git commit 追踪各轮差异

## 场景标签

`代码审查` `AI 写作` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: You wrote a prompt. It works. But is it *good*? Simmer runs your artifact through multiple rounds of criteria-driven
> L18: One skill (`simmer`) with five subskills that run the refinement loop:

## 星数曲线

```mermaid
xychart-beta
    title "2389-research/simmer 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d98ae83e29f9` · [字段定义](../../DATASET.md)*
