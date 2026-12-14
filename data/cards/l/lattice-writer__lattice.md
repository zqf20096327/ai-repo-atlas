# lattice-writer/lattice

⭐ 604 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/lattice-writer/lattice) · [官网](https://lattice-writer.github.io/lattice/) · 组织维护 · 中文 README

**macOS 本地优先 LaTeX/Typst 写作工作区，集成 AI agent 编辑**

基于 GPUI 与 Zed 编辑器的 macOS 原生 LaTeX 与 Typst 写作应用：源码与实时 PDF 并排、SyncTeX 双向跳转、LuaLaTeX 即时预览、模板启动（NeurIPS/ICML/ACL 等）、arXiv 导出 ZIP、文献库管理（arXiv/DOI/Zotero 导入）、参考文献核对、双向 Overleaf 同步与版本历史。AI 部分：Agent 面板运行 Claude Code/Codex 等 CLI 或自配 OpenAI/Anthropic 兼容 API，按标注逐条提出修改并以 diff 呈现；本产品不带模型，需用户自带 agent 或端点。项目保持普通磁盘文件夹，可离线使用并纳入 Git。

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

- Agent 面板运行 Claude Code/Codex 等 CLI 或自配兼容 API 端点，修改以 diff 呈现可撤销
- 实时 PDF 预览、SyncTeX 双向跳转与 LuaLaTeX live preview
- 文献库支持 arXiv/DOI/BibTeX/Zotero 导入并按已发表记录核对参考文献
- 双向 Overleaf 同步，含实时 presence、聊天与 tracked changes

## 适用场景

- 在本地 Mac 上撰写并编译 LaTeX/Typst 论文
- 让 agent 按审稿标注逐条修订稿件并审阅 diff
- 与使用 Overleaf 的合作者双向同步写作
- 管理引文并核对参考文献与已发表记录的一致性

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: A local-first native LaTeX and Typst workspace for macOS, with your papers, your co-authors and an AI agent in the s
> L47: The Agent panel runs Claude Code or Codex, or another agent CLI on your Mac such as Cursor, Antigravity (`agy`), Op

## 星数曲线

```mermaid
xychart-beta
    title "lattice-writer/lattice 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 543 --> 609
    line [548, 550, 557, 563, 569, 570, 573, 572, 574, 578, 590, 591, 592, 593, 600, 604, 603, 604]
```

2026-11-22 548 → 2026-12-14 604（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `20752434f337` · [字段定义](../../DATASET.md)*
