# wycocoyu/cococv

⭐ 190 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/wycocoyu/cococv) · [官网](https://cococv.cn) · 个人维护 · 中文 README

**面向中文求职者的 AI 简历生成与 LaTeX 排版平台**

CocoCV 是面向中文求职场景的全栈 AI 简历平台，覆盖一句话对话生成、PDF/图片简历解析导入（glm-ocr + glm-4.6v）、可解释诊断与 ATS 检查、自然语言增量改写，到双栏可视化排版与 XeLaTeX 高清 PDF 导出的完整流程。除网页工作台外，还提供 CLI 与 Agent Skill，可安装到 Codex、Claude Code 等 AI 编程助手在本地生成简历并导出 HTML/PNG/PDF，本地 Skill 路径无需登录与本地 XeLaTeX，仅需 Python 3.10+。部署默认 SQLite，可选 PostgreSQL 认证栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种起点：AI 对话生成、PDF/图片 OCR 解析导入、内置 LaTeX 模板起步
- 可解释诊断逐字引用简历原文，并输出针对目标岗位 JD 的 ATS 检查清单
- 服务端 XeLaTeX + CTeX 编译，嵌入中文字体 /ToUnicode CMap 与 Logo
- 27 套模板；Agent Skill 支持 Codex、Claude Code、Cursor 等宿主

## 适用场景

- 一句话生成一页纸高清 LaTeX 中文简历并导出 PDF
- 上传已有 PDF/图片简历，解析后对照 JD 改写与诊断
- 在 Codex/Claude Code 里通过 Skill 本地离线生成简历
- 针对目标岗位做 ATS 兼容检查并逐条应用改进建议

## 场景标签

`OCR` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L41: **CocoCV（cococv.cn，原 Resume-Agent）** 是一个面向中文求职场景的全栈 AI 简历平台，打通了从 **一句话对话生成 / PDF 与图片导入 → 可解释简历诊断与 ATS 检查 → 自然语言增量改写
> L47: |🚀 **三种起点自由开局**|支持一句话自然语言引导生成、上传已有 PDF / 图片简历自动解析（`glm-ocr` + `glm-4.6v`），或直接套用内置 LaTeX 标准模板从零编辑|
> L122: |**AI 模型层**|DeepSeek 官方（`deepseek-flash` / `deepseek-v4-pro`）· 智谱 GLM（`glm-ocr` / `glm-4.6v`）|DeepSeek 负责对话、诊断与结构化

## 星数曲线

```mermaid
xychart-beta
    title "wycocoyu/cococv 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 180 --> 191
    line [181, 182, 183, 185, 186, 187, 188, 189, 190, 190]
```

2026-11-16 181 → 2026-12-05 190（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `69cf431b64aa` · [字段定义](../../DATASET.md)*
