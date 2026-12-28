# hanlulong/econ-slides-skill

⭐ 41 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hanlulong/econ-slides-skill) · [官网](https://openecon.ai) · 个人维护

**把经济学论文转成 Beamer 学术报告幻灯片与讲稿的 Agent Skill**

面向 Claude Code 与 Codex 的 Agent Skill：读取论文 PDF/LaTeX，按会议、求职市场、点评人等场景生成分时长度的 Beamer 幻灯与计时讲稿，也可编辑既有 deck、压缩篇幅、做 discussant slides。通过编译 PDF 并逐页检查（9 类阻断性故障清单），数字与原论文核对，保留被删减内容到备份文件。依赖 Python 3.10+、含 XeLaTeX 的 TeX 发行版，可选 PyMuPDF；通过 OpenEcon.ai 插件市场安装或 git clone 链接安装。不生成 PowerPoint/Keynote。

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

- 论文转 Beamer 报告：几分钟到 90 分钟研讨会时长的幻灯与计时讲稿
- 编译后 PDF 逐页检查：9 类阻断性故障（编译错误、溢出、丢帧等）与数字核对
- 编辑既有 deck：改题、更新数字、加 backup slide，删除内容保留到 cut-frames.tex
- 支持自定义样式规则与 4 种主题，兼容任意原生 Beamer 主题

## 适用场景

- 把求职市场论文转成带讲稿的学术报告
- 将 90 分钟研讨会 deck 压缩为 20 分钟会议报告
- 为研讨会论文准备 discussant 点评幻灯
- 演示前检查既有 deck 的编译与排版故障

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: `econ-slides` is an Agent Skill for Claude Code and Codex. It turns a paper into
> L19: economists, keeps your wording and your style, and checks the compiled PDF, not only
> L41: You need Python 3.10+ and a TeX distribution with XeLaTeX (TeX Live, MacTeX, or MiKTeX).

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/econ-slides-skill 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-28"]
    y-axis "stars" 34 --> 42
    line [35, 36, 37, 38, 40, 41, 41]
```

2026-11-29 35 → 2026-12-28 41（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0c3cd6b32484` · [字段定义](../../DATASET.md)*
