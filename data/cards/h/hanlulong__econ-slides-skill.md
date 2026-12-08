# hanlulong/econ-slides-skill

⭐ 37 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/hanlulong/econ-slides-skill) · [官网](https://openecon.ai) · 个人维护

**为经济学者将论文转为带计时讲稿的 Beamer 演示文稿**

面向 Claude Code 与 Codex 的 Agent Skill：读取经济学论文（PDF/LaTeX 源），按 15–90 分钟总时长生成会议、求职报告与评议人（discussant）三类 Beamer 幻灯及逐帧计时讲稿。机制包括：大纲前对论断与数字做出处核对（supported/conflicted 等分类）、compile_deck.py 编译并运行 BibTeX/Biber、check_deck.py 与 check_script.py 检查溢出、引用缺失与计时，输出前对每页 PDF 做视觉检查。需 Python 3.10+、PyMuPDF 及含 XeLaTeX 的 TeX 发行版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 论文→幻灯+逐帧计时讲稿，按 15–90 分钟场合重排论证单元
- 论断与数字出处台账：每条标题映射到表格与页码
- 编译+几何测量+逐页视觉检查的验证闭环
- 支持修改既有 deck 与切换 3 个内置主题或任意 stock Beamer 主题

## 适用场景

- 把实证论文做成 30 分钟会议报告并预留 Q&A 时间
- 为研讨会或求职报告准备 20 分钟讲稿
- 作为评议人快速准备带具体建议的评论 slides
- 在现有机构模板风格上追加附录与讨论页

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: `econ-slides` is an Agent Skill for Claude Code and Codex. AI-generated slides
> L55: 2. **Claim and number provenance.** Before outlining, the skill checks prose
> L68: 5. **A real verification loop.** `compile_deck.py` compiles, runs BibTeX or

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/econ-slides-skill 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 26 --> 38
    line [27, 28, 29, 30, 31, 32, 33, 35, 36, 37, 37]
```

2026-11-08 27 → 2026-12-08 37（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `d31f6577a3ea` · [字段定义](../../DATASET.md)*
