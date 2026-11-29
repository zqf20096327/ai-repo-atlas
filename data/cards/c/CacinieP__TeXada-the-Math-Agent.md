# CacinieP/TeXada-the-Math-Agent

⭐ 83 · Python · AGPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/CacinieP/TeXada-the-Math-Agent) · 个人维护 · 中文 README

**本地公式识别与排版桌面工具：输出可校验的 LaTeX**

TeXada 是本地优先的数学公式 Agent 桌面应用，支持自然语言描述、截图 OCR、残缺 TeX 三种输入，生成可复制/插入的结构化 LaTeX 并提供预览。内置六个独立测试的确定性 TeX 工具（解析、编译、修复、语义 diff、渲染、导出），Planner 不自行修复公式。模型默认使用 MiniCPM-V-4.7-1B 单检查点承担文本与视觉两角色，后端可选内置 llama-server 或 Ollama。明确不计算、不求解、不化简；手写与扫描件未经独立验收测试。提供 macOS/Windows/Linux 安装包。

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

- 自然语言/截图 OCR/残缺 TeX 三类输入转为 LaTeX
- 六个确定性 TeX 工具与两级语义守卫（Operator-Drift Guard、加权 Semantic Diff）
- 内置与命名 MiniCPM-V 4.7 1B 档案走候选生成+工具审查路径
- 矩阵预设支持符号维度，生成零模型 token

## 适用场景

- 把公式截图转成可编译的 LaTeX 用于论文写作
- 用自然语言描述矩阵并生成参数化 TeX
- 修复残缺 TeX 表达式并渲染检查
- 离线环境下本地完成公式转录与预览

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L15:  Recognize, transcribe and typeset math formulas locally.
> L44: It has two model roles: planning/text generation and image understanding/OCR.
> L209:  - **New to TeXada? Choose `Built-in llama-server`** (new-install default). Follow the built-in setup: download th

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-the-Math-Agent 星数(近 18 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29"]
    y-axis "stars" 36 --> 87
    line [40, 41, 40, 47, 51, 52, 57, 58, 61, 64, 69, 71, 73, 76, 78, 80, 83, 83]
```

2026-10-27 40 → 2026-11-29 83（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6094754e0054` · [字段定义](../../DATASET.md)*
