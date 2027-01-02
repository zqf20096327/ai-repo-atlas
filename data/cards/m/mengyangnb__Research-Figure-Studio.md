# mengyangnb/Research-Figure-Studio

⭐ 30 · Python · 推送 2026-12-26 · [GitHub](https://github.com/mengyangnb/Research-Figure-Studio) · 个人维护 · 中文 README

**为科研人员提供论文框架图生成与离线逐格编辑的 Codex skill**

以 Agent Skill 形式发布，将论文 PDF 或 LaTeX 工程交给助手，生成可逐格修改的研究框架图。核心机制是离线 HTML 编辑器：用户双击改格子、拖动模块、箭头随动，支持整稿切换构图与逐对象 AI 改图。产出四种交付物：交互 HTML、Python 标准库重绘脚本、SVG、PDF。安装方式为下载 ZIP 后通过安装脚本分发到各 agent 工具技能目录，生成新图需助手运行 Python 3.9+ 并按 requirements.txt 装依赖。公开包不含原论文图与完整参考图库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 HTML / Python / SVG / PDF 四种导出，HTML 支持逐格离线编辑
- 一个 Skill 安装器适配 8 种 agent 工具（Codex、Claude Code、Cursor 等）
- 内置 47 个科研图形与 14 个基础组件，以及 298 张参考图的构图图谱
- 支持通过 Ctrl+K 选中对象后以一句话交给通用 Agent 修改并预览差异

## 适用场景

- 为自己的论文生成可编辑的方法框架图
- 审稿或组会前统一调整图面配色与投稿排版
- 在 Python 中批量修改图参数后重新导出 PDF

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11:  Agent Skill
> L70: **Windows** 解压后进入含 `SKILL.md` 的文件夹，双击 `Install-Windows.cmd`。**macOS / Linux** 在该文件夹运行 `python3 install.py`。安装器只复制选定
> L83: 安装后新开会话，附上论文 PDF 或 LaTeX 工程。有实现代码、实测样本或投稿模板时可以一起提供。无需预先写图注。

## 星数曲线

```mermaid
xychart-beta
    title "mengyangnb/Research-Figure-Studio 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 32
    line [14, 20, 21, 23, 24, 26, 27, 30, 31, 30, 30]
```

2026-12-21 14 → 2027-01-02 30（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `92b5a3cc5e3d` · [字段定义](../../DATASET.md)*
