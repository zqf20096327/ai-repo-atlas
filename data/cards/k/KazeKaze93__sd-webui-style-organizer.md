# KazeKaze93/sd-webui-style-organizer

⭐ 42 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/KazeKaze93/sd-webui-style-organizer) · 个人维护

**为 SD WebUI 提供可视化样式网格选择扩展**

AUTOMATIC1111/Forge/reForge 的 WebUI 扩展，用可搜索的卡片网格替代默认样式下拉框，支持分类浏览、来源过滤、收藏、预设、备份导入导出、缩略图生成与拖拽排序。以 ES 模块脚本载入宿主，另提供 LoRA 只读侧栏视图与手动获取 CivitAI 标题；类别支持 {sg:...} 通配符在生成时随机展开样式。要求 A1111≥1.1.0，通过 Extensions URL 或 git clone 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可搜索、可分类过滤的样式卡片网格，替代默认样式下拉框
- LoRA 侧栏视图（从磁盘扫描，只读）与可选 CivitAI 标题补全
- {sg:category} 通配符在生成时随机展开样式，支持排除与前缀 glob 语法
- 收藏、预设、备份、导入/导出与缩略图管理工具

## 适用场景

- 在 txt2img/img2img 中快速浏览并应用大量提示词样式
- 管理多个样式 CSV 来源并按类别筛选去重
- 为 LoRA 模型生成缩略图并可视化浏览选用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Style Grid for Stable Diffusion WebUI (Forge, reForge, A1111)
> L3: Style Grid replaces the default style dropdown with a fast, visual interface for browsing, selecting, and applying s

## 星数曲线

```mermaid
xychart-beta
    title "KazeKaze93/sd-webui-style-organizer 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-14", "2026-12-06"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-06 40 → 2026-12-06 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a75e64edc6c3` · [字段定义](../../DATASET.md)*
