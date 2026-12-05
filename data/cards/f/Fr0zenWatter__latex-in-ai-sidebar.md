# Fr0zenWatter/latex-in-ai-sidebar

⭐ 45 · Python · 推送 2026-11-03 · [GitHub](https://github.com/Fr0zenWatter/latex-in-ai-sidebar) · 个人维护 · 中文 README

**AI 应用侧栏内的 LaTeX 工作区：写作、改稿与审阅**

嵌入 AI 应用侧栏的 LaTeX/Markdown 写作环境，通过 Codex 或 DeepSeek Harness 调用（如 latex-codex、latex-deepseek）。核心机制：选中文本或 PDF 框选添加注释并发送到主聊天；AI 编辑以红/绿差异在源码与 PDF 中呈现，可逐条保留或撤销；支持内部注释不进入主聊天、可点击的论文引用定位原文、嵌套侧对话分支、本地源码与 PDF 历史对比恢复，以及基于本地 TeX 引擎的 Markdown 转 PDF。编辑器提供 Vim/Emacs 模式、语法高亮与命令补全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编辑以红/绿差异呈现，可逐条 Keep 或 Undo
- PDF 框选定位源文并添加内部注释，与主聊天隔离
- 可点击论文引用，跳转源码与 PDF 原文位置
- 本地源码与 PDF 历史对比与版本恢复

## 适用场景

- 在 AI 应用侧栏中撰写和修改 LaTeX 论文
- 让 AI 修改稿件并逐条审查改动
- 阅读论文时围绕段落开侧对话并引用定位原文
- 将 Markdown 笔记用本地 TeX 引擎编译为 PDF

## 场景标签

`AI 写作` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **Your LaTeX workspace inside your AI app.**
> L7: Bring the final step of research into your AI app's sidebar: write LaTeX and Markdown, discuss passages and formulas
> L51: - **Editor features:** Standard editing by default, with optional Vim and Emacs modes, syntax highlighting, command

## 星数曲线

```mermaid
xychart-beta
    title "Fr0zenWatter/latex-in-ai-sidebar 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-20", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 34 --> 46
    line [40, 35, 41, 42, 43, 44, 45, 45]
```

2026-11-02 40 → 2026-12-05 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7ddd4362e10d` · [字段定义](../../DATASET.md)*
