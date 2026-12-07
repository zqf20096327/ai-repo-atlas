# addsumtech/slides_maker

⭐ 727 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/addsumtech/slides_maker) · [官网](https://slides.addsum.top) · 组织维护 · 中文 README

**把论文/代码/文档转成可编辑 PPTX 的 AI 技能**

slide-maker 是一个在支持 skills 的 AI 助手中运行的技能，读取论文、仓库、文档或主题，规划内容并生成可在 PowerPoint 中编辑的 .pptx，同时保留生成与修订脚本。工作流分六步：定义任务、读取材料、确认大纲与设计、构建并检查、查看与评审、对话式修订。内含 30 套模板（各两种配色、七种页面类型）、12 个中英文示例 deck、多级独立评审（fast/standard/thorough/none）与本地记忆文件 memory.py。运行消耗用户已有的 AI 订阅或 API 额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成原生可编辑 PPTX：文本框、形状与原生图表对象，非截图
- 30 套模板库与 12 个示例 deck，支持中英文
- Actor–critic 评审循环与盲读回检，三级评审档位可选
- memory.py 本地存储偏好与 taught rules，供任意 agent 读取

## 适用场景

- 把论文转成组会或答辩演示文稿
- 用公司既有 PPTX 作为参考生成品牌风格 deck
- 从笔记生成课堂课件或社交媒体图文卡片
- 生成融资 pitch deck 并做多轮独立评审

## 场景标签

 · 领域:办公/内容生成

## 证据(README 行号)

> L16: slide-maker is an open-source AI skill for creating editable presentations. It runs in AI assistants that support s
> L38: npx skills add addsumtech/slides_maker
> L224: |Any agent runtime|Claude Code, Codex and other agents run the same scripts; Codex runs get an extra delivery gate

## 星数曲线

```mermaid
xychart-beta
    title "addsumtech/slides_maker 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 608 --> 737
    line [618, 657, 664, 662, 666, 667, 668, 669, 673, 677, 679, 681, 684, 685, 686, 694, 699, 704, 709, 711, 715, 719, 721, 723, 724, 727]
```

2026-11-07 618 → 2026-12-07 727（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `99313a76b977` · [字段定义](../../DATASET.md)*
