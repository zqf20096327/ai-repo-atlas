# ketle-man/ComfyUI-Workflow-Studio

⭐ 23 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ketle-man/ComfyUI-Workflow-Studio) · 个人维护 · 中文 README

**ComfyUI 的工作流与素材管理、批量生成插件**

以 ComfyUI 自定义节点形式提供的工作流与素材管理界面：集中管理 workflow、模型、图片与提示词，支持画布快照导入导出、Send to Canvas 直接调用工作流、GenerateUI 六页签批量生成（跨模型/采样器/提示词/工作流）、基于文件夹的 Image Feeder 连续生成，以及实验性 I2I 批量生成。AI 相关功能包括提示词辅助撰写/翻译/标签生成、Ollama 生成工作流摘要、Gallery 语义图片搜索。行 79 记录其决策模型评估未通过，兼容性检查采用规则实现。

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

- 工作流/模型/图片/提示词统一管理，徽章过滤与全文搜索
- GenerateUI 批量生成与 Image Feeder 文件夹连续生成
- 画布快照自动存为 PNG 缩略图并内嵌 workflow JSON
- Ollama 生成工作流摘要、Gallery 语义搜索、内置翻译工具

## 适用场景

- 集中管理大量 ComfyUI 工作流并按徽章和搜索快速定位
- 跨模型与提示词批量出图或按文件夹连续生成
- 把图片中内嵌的生成参数直接拖回画布复用

## 场景标签

`图像生成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L3: A comprehensive workflow, asset management, and generation UI plugin for ComfyUI.
> L72: - **AI summary** — generate workflow descriptions using Ollama
> L12: **⚡ GenerateUI** — a productivity-focused generation tab connected to every other tab

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/ComfyUI-Workflow-Studio 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `31f916e4a468` · [字段定义](../../DATASET.md)*
