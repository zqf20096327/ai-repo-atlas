# ketle-man/ComfyUI-Workflow-Studio

⭐ 23 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ketle-man/ComfyUI-Workflow-Studio) · 个人维护

**ComfyUI 的工作流与资产管理及生成 UI 插件**

面向 ComfyUI 用户的插件，将工作流、模型、图片、提示词集中在一个面板中管理：支持缩略图/表格浏览、标签过滤、全文搜索、画布快照导入、拖拽发送工作流到画布（UI/API 格式），以及读取图片/JSON 中的生成参数元数据。GenerateUI 生成页提供跨模型/采样器/提示词的批量生成与基于文件夹的连续生成；AI 功能包括基于 Ollama 的工作流描述生成、提示词写作辅助与翻译、Gallery 语义图片搜索。以 ComfyUI 自定义节点形式安装使用。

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

- 工作流/模型/图片/提示词集中管理与元数据读取
- Send to Canvas 支持将工作流以 UI 和 API 格式发送到 ComfyUI 画布
- GenerateUI 批量生成与 Image Feeder 文件夹连续生成
- Ollama 生成工作流摘要、语义图片搜索

## 适用场景

- 整理和检索大量 ComfyUI 工作流与生成产物
- 批量跑不同模型/采样器/提示词组合生成图片
- 通过语义描述在图库中找图
- 从图片元数据还原生成参数并复用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A comprehensive workflow, asset management, and generation UI plugin for ComfyUI.
> L72: - **AI summary** — generate workflow descriptions using Ollama

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/ComfyUI-Workflow-Studio 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-23", "2026-12-25"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-26 21 → 2026-12-25 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `9ec17bff72db` · [字段定义](../../DATASET.md)*
