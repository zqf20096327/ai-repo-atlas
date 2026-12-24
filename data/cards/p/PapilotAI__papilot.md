# PapilotAI/papilot

⭐ 584 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PapilotAI/papilot) · [官网](https://papilot.ai) · 组织维护 · 中文 README

**面向学术写作者的 AI LaTeX 编辑器：在 PDF 上标注并审阅 agent 修改**

一款开源 LaTeX/文档编辑器，工作流围绕 PDF 展开：用户在 PDF 上圈选句子、公式或图并写修改意见，agent 获取对应源码行执行编辑；每次修改以排版后的前后对照呈现，需接受才落入文档。每个任务在独立 Git worktree 中运行，接受后的变更经 commit 进入 Git 历史，并可与 Overleaf 双向实时同步。提供 macOS/Windows/Linux 安装包与 npm CLI，需 Git、TeX 发行版与已登录的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 上圈选标注即向 agent 下达修改指令，自动定位源文件行
- 修改以排版前后对照呈现，Accept/Reject/Comment 人工把关
- 任务在独立 Git worktree 运行，与 Overleaf 双向实时同步
- 支持接入 Codex、Claude、Cursor、Copilot 等多种 agent 与模型

## 适用场景

- 学术论文写作中让 AI 改稿并在 PDF 上逐条审阅
- 与仍使用 Overleaf 的合作者并行协作写作
- 从论文/期刊/会议模板创建可编译文档

## 场景标签

`AI 写作` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: PapilotPapilot **Next-Generation AI LaTeX Editor**
> L31: Each edit comes back as a before-and-after on the PDF or rendered page. Accept, reject or comment on it; nothing re
> L117:  Free and open source. Needs Git, a TeX distribution and a signed-in agent.

## 星数曲线

```mermaid
xychart-beta
    title "PapilotAI/papilot 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 404 --> 600
    line [420, 434, 440, 449, 457, 461, 472, 485, 493, 496, 499, 502, 511, 525, 527, 529, 531, 534, 531, 535, 551, 559, 556, 557, 569, 582, 584]
```

2026-11-25 420 → 2026-12-24 584（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7145d6f9d334` · [字段定义](../../DATASET.md)*
