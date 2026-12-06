# CacinieP/TeXada-the-Math-Agent

⭐ 83 · Python · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/CacinieP/TeXada-the-Math-Agent) · 个人维护 · 中文 README

**本地运行的数学公式 Agent：自然语言/图像/残缺 TeX 转 LaTeX**

本地优先的桌面工具，将自然语言描述、公式截图或残缺 TeX 转成可检查的 LaTeX 并预览。采用 Planner-Agent 架构，配六个独立测试的确定性 TeX 工具（解析、编译、修复、语义 diff、渲染、导出），并用 MiniCPM-V 4.7 1B 检查点同时承担文本生成与 OCR。明确不做计算、化简、求值与证明；手写体与扫描页未经独立验收，历史测试记录包含错误提交结果。提供 macOS/Windows/Linux 安装包，支持内置 llama-server 或本地 Ollama 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言、公式截图、残缺 TeX 三类输入转 LaTeX 并本地渲染预览
- 单 MiniCPM-V-4.7-1B 检查点同时承担规划与 OCR 两个角色
- 六种确定性 TeX 工具（parse/compile/repair/semantic_diff/render/export）独立可测
- 矩阵预设支持 1–20 维参数化生成，零模型 token 本地运行

## 适用场景

- 把论文截图里的公式转成可复制的 LaTeX
- 用自然语言描述生成参数化矩阵等结构化公式
- 修复缺括号等残缺 TeX 表达式并预览编译结果

## 场景标签

`OCR` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15:  Recognize, transcribe and typeset math formulas locally.
> L41: It has two model roles: planning/text generation and image understanding/OCR.
> L90: |Desktop insertion|Native cursor insertion on macOS/Windows and copying for manual paste on Linux. Target-text acce

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-the-Math-Agent 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-06"]
    y-axis "stars" 36 --> 87
    line [40, 47, 51, 52, 57, 58, 61, 64, 69, 71, 73, 76, 78, 80, 83, 83]
```

2026-11-06 40 → 2026-12-06 83（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9684ff0c2aaf` · [字段定义](../../DATASET.md)*
