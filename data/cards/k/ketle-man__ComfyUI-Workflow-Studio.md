# ketle-man/ComfyUI-Workflow-Studio

⭐ 22 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ketle-man/ComfyUI-Workflow-Studio) · 个人维护

**给 ComfyUI 用户的 workflow 与素材管理、生成界面插件**

面向 ComfyUI 的自定义节点插件，提供工作流/模型/图片/提示词的集中管理与缩略图浏览，附带拖拽发送到画布、图像元数据查看、语义图片搜索。GenerateUI 标签页提供批量生成、图片流式生成与逐迭代关键帧的实验性 I2I 批量生成。内置 AI 工具：基于 Ollama 生成工作流摘要，以及提示词辅助、翻译与标签生成。支持从文件/剪贴板导入导出工作流（UI 与 API 格式），并提供 GenerateUI 兼容性检查（基于规则，非模型判定）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作流/模型/图片/提示词一体化管理，支持徽章过滤与全文搜索
- Send to Canvas 将工作流直接发送到 ComfyUI 画布（UI/API 格式）
- GenerateUI 支持跨模型/采样器/提示词/工作流的批量生成
- 基于 Ollama 的工作流 AI 摘要与 AI 提示词辅助/翻译/标签生成

## 适用场景

- 集中整理我的 ComfyUI 工作流库并快速检索
- 批量跑不同模型和提示词的出图组合
- 用自然语言描述来查找图库中的历史图片
- 把工作流一键拖到画布继续编辑生成

## 场景标签

`图像生成` `提示工程` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: A comprehensive workflow, asset management, and generation UI plugin for ComfyUI.
> L8: - AI-powered prompt writing assistance, translation, and tag generation
> L72: - **AI summary** — generate workflow descriptions using Ollama

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/ComfyUI-Workflow-Studio 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-29", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `caf0e9df0275` · [字段定义](../../DATASET.md)*
