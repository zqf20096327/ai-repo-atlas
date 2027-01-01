# lattice-writer/lattice

⭐ 641 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lattice-writer/lattice) · [官网](https://lattice-writer.github.io/lattice/) · 组织维护 · 中文 README

**面向 macOS 学术写作者的本地优先 LaTeX/Typst 工作区，内置 AI Agent**

基于 GPUI 与 Zed 编辑器的原生 macOS 应用，将 LaTeX/Typst 源码编辑、实时 PDF 预览、文献库（arXiv/DOI/Zotero 导入与参考文献核查）、批注修订、双向 Overleaf 同步、版本历史与 Git 放在同一窗口。AI 部分为 Agent 面板：运行 Claude Code、Codex 等本地 Agent CLI 或自定义模型端点，读取项目并生成带 diff 的文件修改；应用本身不附带模型或订阅。提供 DMG、Homebrew 安装，另有实验性 Linux/Windows 构建，LaTeX 编译依赖用户自备的 TeX Live/MacTeX。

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

- Agent 面板接入 Claude Code/Codex 等 CLI 或自定义模型端点，改动以 diff 呈现
- LuaLaTeX 实时段落级预览（rtex）与 Typst 即输即编译
- 参考文献批量核查（Semantic Scholar 等来源）并支持逐条或批量修复
- 双向 Overleaf 同步，含在线状态、聊天、评论与 tracked changes

## 适用场景

- 在本地离线写论文并保留与 Overleaf 双向同步
- 用 AI Agent 按批注逐条修订稿件并审查改动
- 管理引用文献并批量核查参考文献记录
- 从 NeurIPS/ICML/ACL 等会议模板快速开稿并导出 arXiv ZIP

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A local-first native LaTeX and Typst workspace for macOS, with your papers, your co-authors and an AI agent in the s
> L48: The Agent panel runs Claude Code or Codex, or another agent CLI on your Mac such as Cursor, Antigravity (`agy`), Op
> L91: Lattice's native Mac app runs on macOS 14 or later, Apple silicon or Intel, and builds LaTeX with your own MacTeX o

## 星数曲线

```mermaid
xychart-beta
    title "lattice-writer/lattice 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 566 --> 647
    line [572, 574, 578, 590, 591, 592, 593, 600, 604, 603, 604, 610, 613, 614, 618, 622, 624, 625, 626, 628, 629, 640, 641]
```

2026-12-02 572 → 2027-01-01 641（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3cfbd446c9e1` · [字段定义](../../DATASET.md)*
