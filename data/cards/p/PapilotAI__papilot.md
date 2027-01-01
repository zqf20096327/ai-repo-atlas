# PapilotAI/papilot

⭐ 613 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PapilotAI/papilot) · [官网](https://papilot.ai) · 组织维护

**面向学术写作者的 AI LaTeX 编辑器：在 PDF 上标注并审阅 agent 改稿**

以 PDF 为工作界面的桌面 LaTeX 编辑器：用户在 PDF 上圈选句子、公式或图并附批注，agent 据此获取对应源码行进行修改；每次修改以排版后的前后对比呈现，需手动接受/拒绝/评论后才会进入文档。每次任务在独立 Git worktree 中运行，接受后可提交并保留历史；支持与 Overleaf 双向实时同步、手机端远程审阅，以及论文/期刊/会议/海报等模板库（含 Typst Universe 与 400+ 会议模板索引）。通过 Homebrew/Scoop/APT/AUR/Nix/npm 安装，需 Git、TeX 发行版与已登录的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 圈选标注，agent 获取精确源码行
- 改动以排版前后对比呈现，接受后才写入文档
- 与 Overleaf 双向实时同步（约一秒延迟）
- 每任务独立 Git worktree，改动可提交追溯

## 适用场景

- 写作论文时在 PDF 上直接指示 AI 修改句子或公式
- 与仍使用 Overleaf 的合作者实时协同写作
- 从期刊/会议模板一键创建可编译文档
- 通过手机或平板远程审阅并接受改动

## 场景标签

`编码 Agent` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L3:  Don't&nbsp;read&nbsp;or&nbsp;write&nbsp;<code>.tex</code>&emsp; Just&nbsp;work&nbsp;on&nbsp;the&nbsp;PDF
> L117:  Free and open source. Needs Git, a TeX distribution and a signed-in agent.
> L131:  1. Open your document: a folder, a Markdown file, an Overleaf project or a template. 2. Mark the page. 3. The age

## 星数曲线

```mermaid
xychart-beta
    title "PapilotAI/papilot 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 458 --> 627
    line [472, 485, 493, 496, 499, 502, 511, 525, 527, 529, 531, 534, 531, 535, 551, 559, 556, 557, 569, 582, 584, 592, 593, 596, 600, 612, 613]
```

2026-12-02 472 → 2027-01-01 613（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `efb0543439c4` · [字段定义](../../DATASET.md)*
