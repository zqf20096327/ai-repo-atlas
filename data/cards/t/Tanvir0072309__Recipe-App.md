# Tanvir0072309/Recipe-App

⭐ 16 · JavaScript · 推送 2026-02-06 · [GitHub](https://github.com/Tanvir0072309/Recipe-App) · 个人维护

**输入食材即可用 AI 生成分步食谱的全栈网页应用**

React + Node.js 全栈应用：用户提交食材，后端经 Groq LLM API 生成分步食谱，前端以响应式 UI 展示。API key 通过后端处理不暴露给前端，支持加载态与撤销上次生成结果，并通过 html2canvas 实现一键导出食谱截图（图库/下载）。README 未见安装命令与部署细节，仅给出前后端项目结构与所用的 API 集成（aiService.js）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于用户食材经 Groq LLM 生成分步食谱
- API 通过 Node.js/Express 后端处理，key 不暴露前端
- html2canvas 一键导出食谱截图（图库/下载）
- 支持加载态与撤销上次生成的食谱

## 适用场景

- 家里只剩几样食材时生成完整食谱
- 把生成好的食谱截图保存或分享
- 学习前后端 AI API 集成的项目参考

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: AI Recipe Generator is a modern full-stack web application that creates step-by-step cooking recipes using artificia
> L11: - 🤖 Generate AI-powered recipes
> L29: - Groq AI API (LLM)

## 星数曲线

```mermaid
xychart-beta
    title "Tanvir0072309/Recipe-App 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-16 16 → 2026-12-22 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4980822cbf39` · [字段定义](../../DATASET.md)*
