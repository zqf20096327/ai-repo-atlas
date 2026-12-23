# AnuragTimilsina/deutsch-cv-tailor

⭐ 26 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/AnuragTimilsina/deutsch-cv-tailor) · 个人维护

**面向德国求职市场的本地 AI 简历定制工作室**

本地运行的 AI 简历（CV）定制工具：粘贴职位描述，导入 Master CV 与最多 3 个 Side CV，回答 AI 生成的补缺问题，生成德语 Lebenslauf 或英语 ATS 友好的 LaTeX 简历并在本地编译为 PDF。内置 4 个 Overleaf 风格模板、分屏 LaTeX/PDF 编辑器、照片裁剪、ATS 启发式审计与用户批准的优化循环。FastAPI 后端 + React 前端，数据默认存本地，支持云端或 Ollama 本地推理。另附独立 Python CLI 供 AI coding agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LLM 支持：Gemini、OpenAI、Anthropic、Ollama 及 OpenAI-Compatible 端点，带实时模型发现与降级回退
- 本地 LaTeX 编译（tectonic/xelatex/pdflatex）与分屏 CodeMirror 编辑器
- 4 个 Overleaf 风格模板与 ATS 启发式审计
- Master CV + 3 Side CV 结构与可编辑 Q&A 记忆

## 适用场景

- 针对德国/国际职位定制德语 Lebenslauf 或英语 ATS 简历
- 扫描版 PDF 简历导入与本地编辑编译
- 通过 CLI 让 AI agent 执行完整简历定制流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: An open-source AI CV tailoring studio and portable AI skill (`SKILL.md`) built for the German and international job 
> L14: - **Multi-LLM Support with Live Model Discovery & Dynamic Fallbacks:** Choose between **Google Gemini** (free-tier 
> L10: Paste any job description, bring your **Master CV** plus up to **3 Side CVs**, answer targeted AI-generated gap-fil

## 星数曲线

```mermaid
xychart-beta
    title "AnuragTimilsina/deutsch-cv-tailor 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 27
    line [18, 23, 24, 25, 26, 26]
```

2026-12-10 18 → 2026-12-23 26（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ea2a97aeded0` · [字段定义](../../DATASET.md)*
