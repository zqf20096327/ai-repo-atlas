# addsumtech/slides_maker

⭐ 771 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/addsumtech/slides_maker) · [官网](https://slides.addsumtech.com/) · 组织维护 · 中文 README

**在 Claude Code/Codex 中生成可编辑 PPTX 的技能**

以 AI 助手技能形式分发：用户在 Claude Code 或 Codex 中给出论文、代码仓库、文档或主题，技能规划大纲、提供四套真实渲染的设计方向供选择，再逐页构建原生可编辑的 PPTX（文本框、形状、图表数值可改），并输出 PDF、浏览器预览与演讲者备注。内置 30 套模板与示例成品库；构建后有确定性检查（溢出、重叠、字体、对比度、数字溯源）与独立评审回合（fast/standard/thorough 三级）。运行消耗用户已有的 AI 订阅或 API 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成原生可编辑 PPTX：文本、形状与图表数值可在 PowerPoint 中修改
- 30 套模板（每套两配色、七类页面）及 30 个成品示例 deck
- 构建后确定性检查加独立 critic 评审循环（三级 review 档位）
- 本地记忆机制：memory.py recall/forget 管理用户偏好

## 适用场景

- 把论文转成组会或学术报告演讲稿
- 为代码仓库生成面向新成员的架构介绍演示
- 用公司自有 PPTX 作为模板批量产出汇报材料

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: slide-maker is an open-source skill for the AI assistant you already use. Give it a paper, a repository, a document
> L190: |Any agent runtime|Claude Code, Codex and other agents run the same scripts; Codex runs get an extra delivery gate
> L166: The skill is free. Running it uses your AI subscription or API credits; slide count, source length, image generati

## 星数曲线

```mermaid
xychart-beta
    title "addsumtech/slides_maker 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 698 --> 777
    line [704, 709, 711, 715, 719, 721, 723, 724, 727, 730, 733, 734, 736, 737, 739, 744, 747, 751, 754, 755, 757, 759, 768, 771]
```

2026-11-28 704 → 2026-12-27 771（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c43132bdca51` · [字段定义](../../DATASET.md)*
