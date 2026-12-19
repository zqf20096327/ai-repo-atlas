# CacinieP/TeXada-the-Math-Agent

⭐ 80 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/CacinieP/TeXada-the-Math-Agent) · 个人维护 · 中文 README

**本地运行的数学公式识别排版桌面应用：转写为 LaTeX 并预览**

面向终端用户的本地公式工具：接受自然语言描述、公式截图或残缺 TeX 输入，产出结构化 LaTeX 并提供校验、修复、渲染、语义 diff 与导出。内置 MiniCPM-V-4.7-1B 检查点同时承担文本生成与 OCR 两种角色，也可切换到 Ollama 或 OpenAI 兼容云端点。架构为 Planner 加六个确定性 TeX 工具的循环，并带有边界执行与算子漂移守卫。明确不做计算、求解、化简与证明；手写与扫描页尚未经独立验收，需人工比对转写结果。提供 macOS/Windows/Linux 安装包，无需 Python 或源码。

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

- 自然语言/截图/残缺 TeX → 可复制 LaTeX，含预览与校验
- Planner + 六个确定性 TeX 工具（parse/compile/repair/diff/render/export）
- 内置 MiniCPM-V-4.7-1B 单检查点兼任文本与 OCR，支持切换 Ollama 后端
- 矩阵预设（7 类参数化）、历史记录与可观测运行日志

## 适用场景

- 把公式截图或口述描述转成可粘贴的 LaTeX
- 修复残缺 TeX 表达式并本地渲染预览
- 生成指定尺寸与结构的矩阵 LaTeX 代码
- 离线环境下完成公式录入与桌面光标插入

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L15:  Recognize, transcribe and typeset math formulas locally.
> L42: It has two model roles: planning/text generation and image understanding/OCR.
> L207:  - **New to TeXada? Choose `Built-in llama-server`** (new-install default). Follow the built-in setup: download th

## 星数曲线

```mermaid
xychart-beta
    title "CacinieP/TeXada-the-Math-Agent 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 72 --> 86
    line [73, 76, 78, 80, 83, 85, 82, 82]
```

2026-11-20 73 → 2026-12-19 82（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `283454a8abc3` · [字段定义](../../DATASET.md)*
