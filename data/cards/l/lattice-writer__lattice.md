# lattice-writer/lattice

⭐ 603 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/lattice-writer/lattice) · [官网](https://lattice-writer.github.io/lattice/) · 个人维护 · 中文 README

**给 macOS 学术写作者的本地优先 LaTeX/Typst 工作区，内置 AI agent**

基于 GPUI 与 Zed 编辑器的 macOS 原生 LaTeX/Typst 写作应用：源码与 PDF 并排、SyncTeX 双向跳转、LuaLaTeX 实时预览、学术模板、arXiv 导出 ZIP、参考文献校验、双向 Overleaf 同步与版本历史。Agent 面板运行用户自己的 Claude Code/Codex 等 agent CLI，或在设置中配置 OpenAI/Anthropic 兼容 API 端点；每次编辑以 diff 呈现，可审阅或撤销。应用本身不附带模型与 AI 订阅。LaTeX 编译依赖用户自装的 TeX Live/MacTeX（可由应用代装 BasicTeX），Typst 无需 TeX。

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

- Agent 面板接入 Claude Code/Codex/Cursor 等 agent CLI 或自配兼容 API 端点，不内置模型
- LuaLaTeX 实时段落预览与 Typst 边写边编译
- 双向 Overleaf 同步，含在线状态、聊天与 tracked changes
- 参考文献对照已发表记录校验并按类别分组修复

## 适用场景

- 本地撰写论文并与 Overleaf 合作者实时同步
- 让 agent 按批注逐条提议修改并逐项接受/拒绝
- 通过 arXiv ID/DOI/BibTeX 导入文献并一步引用
- 从 NeurIPS/ICML/ACL 等模板新建论文项目

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A local-first native LaTeX and Typst workspace for macOS, with your papers, your co-authors and an AI agent in the s
> L47: The Agent panel runs Claude Code or Codex, or another agent CLI on your Mac such as Cursor, Antigravity (`agy`), Op
> L49: Lattice comes with no model and no AI subscription of its own.

## 星数曲线

```mermaid
xychart-beta
    title "lattice-writer/lattice 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 543 --> 609
    line [548, 550, 557, 563, 569, 570, 573, 572, 574, 578, 590, 591, 592, 593, 600, 604, 603]
```

2026-11-22 548 → 2026-12-13 603（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5225c256aa75` · [字段定义](../../DATASET.md)*
