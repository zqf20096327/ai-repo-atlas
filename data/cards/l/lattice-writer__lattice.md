# lattice-writer/lattice

⭐ 618 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lattice-writer/lattice) · [官网](https://lattice-writer.github.io/lattice/) · 组织维护 · 中文 README

**macOS 本地优先 LaTeX/Typst 写作应用：集成文献库、Overleaf 同步与 AI agent**

基于 GPUI 与 Zed 编辑器的 macOS 原生学术写作工作区，支持 LaTeX 实时编译预览、LuaLaTeX 实时段落渲染、Typst 即时排版，内置文献库（arXiv/DOI/Zotero 导入与参考文献核验）、双向 Overleaf 同步、批注修订流程与版本时间线。AI 部分通过 Agent 面板运行 Claude Code、Codex 等本地 agent CLI 或自定义模型端点，对每次修改生成可审查的 diff；应用自身不附模型或订阅。另提供实验性 Linux（AppImage）与 Windows 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LaTeX/Typst 实时预览与 SyncTeX 双向跳转，arXiv 一键导出
- Agent 面板接入 Claude Code/Codex 等 CLI 或自定义 API 端点，改动以 diff 呈现
- 文献库支持 arXiv/DOI/Zotero 导入与基于 Semantic Scholar 的参考文献核验
- 双向 Overleaf 同步（在线协作、评论、tracked changes）

## 适用场景

- 在 Mac 上本地写作并编译 LaTeX 论文，用模板起步（NeurIPS/ICML/ACL 等）
- 通过 agent 批注逐条修订论文段落并审查每处改动
- 与留在 Overleaf 的合作者双向同步稿件
- 管理引用文献并核验参考文献条目准确性

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A local-first native LaTeX and Typst workspace for macOS, with your papers, your co-authors and an AI agent in the s
> L48: The Agent panel runs Claude Code or Codex, or another agent CLI on your Mac such as Cursor, Antigravity (`agy`), Op
> L50: Lattice comes with no model and no AI subscription of its own.

## 星数曲线

```mermaid
xychart-beta
    title "lattice-writer/lattice 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 541 --> 625
    line [548, 550, 557, 563, 569, 570, 573, 572, 574, 578, 590, 591, 592, 593, 600, 604, 603, 604, 610, 613, 614, 618, 618]
```

2026-11-22 548 → 2026-12-21 618（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `450afc6a3555` · [字段定义](../../DATASET.md)*
