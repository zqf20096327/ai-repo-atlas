# xintu1314/pptbench

⭐ 12 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xintu1314/pptbench) · [官网](https://pptbench.dev) · 个人维护 · 中文 README

**面向 AI 编码 agent 的 HTML PPT 设计系统库与可编辑 PPTX 导出工作台**

面向使用 AI 编码 agent 的用户：提供 24 套中英双语 16:9 HTML 幻灯片设计系统（公开仓库含 3 套 MIT 免费系统），配合可视化工作台（行内文本编辑、C 键元素标注、离线 HTML 导出）与原生可编辑动画 .pptx 导出（Playwright + python-pptx 渲染 1600×900 DOM 为 PowerPoint 文本框、表格与 OOXML 动画）。通过远程 Streamable HTTP MCP 与本地 14 工具 stdio MCP 两种方式供 Claude Code、Cursor、Codex、Windsurf、Antigravity 等工具调用；21 套 Pro 系统需付费激活后经签名私有下载获取。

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

- 24 套中英双语设计系统共 406 页，仓库免费含 3 套 MIT 系统
- 零安装远程 MCP + 本地 14 工具 stdio MCP
- 原生可编辑动画 .pptx 导出（真实文本框/表格/OOXML 入场动画）
- C 键画布标注工作流：用户标注后由 agent 经 get_feedback 读取迭代

## 适用场景

- 让 AI 编码 agent 按设计系统生成商务报告或路演幻灯
- 在工作台中可视化微调 AI 生成的 HTML 幻灯并导出 PPTX
- 为产品发布、课程教学等场景复用双语幻灯模板

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L4: Pick a design system. Hand it to your AI coding agent. Ship editable HTML & PowerPoint decks.
> L22: - **Zero-Install Remote MCP + 14-Tool Local MCP** — works out of the box with Claude Code, Cursor, Codex, Windsurf,

## 星数曲线

```mermaid
xychart-beta
    title "xintu1314/pptbench 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-30 11 → 2027-01-01 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e9dd79497e13` · [字段定义](../../DATASET.md)*
