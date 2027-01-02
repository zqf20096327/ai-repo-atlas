# KazeKaze93/sd-webui-style-organizer

⭐ 41 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/KazeKaze93/sd-webui-style-organizer) · 个人维护

**为 SD WebUI 提供网格化提示词样式浏览与选择的面板**

一个替换 AUTOMATIC1111/Forge/reForge 默认样式下拉框的 WebUI 扩展：以可视卡片网格浏览、搜索、分类筛选并应用提示词样式，支持收藏、去重的 All Sources 视图、拖拽排序、预设、备份导入导出、缩略图生成。还从磁盘扫描 LoRA 并以侧边栏卡片展示，支持手动从 CivitAI 获取标题。以 JavaScript 模块 + Python 钩子实现，安装方式为 WebUI 扩展 URL 安装或 git clone 到 extensions 目录。要求 AUTOMATIC1111 ≥1.1.0。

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

- 分类浏览、源过滤、收藏与预设管理的样式卡片网格
- 磁盘扫描 LoRA 并生成只读卡片视图（可选 CivitAI 标题获取）
- 类别级 {sg:…} 通配符 token，生成时按种子随机抽取样式
- 缩略图批量生成与清理工具

## 适用场景

- 在 SD WebUI 中用可视化网格快速挑选和组合提示词样式
- 整理多个 CSV 样式源并去重浏览
- 管理收藏样式与可复用的预设组合
- 查看已安装 LoRA 的卡片列表

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Style Grid replaces the default style dropdown with a fast, visual interface for browsing, selecting, and applying s
> L22: ## Requirements

## 星数曲线

```mermaid
xychart-beta
    title "KazeKaze93/sd-webui-style-organizer 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [42, 41, 41]
```

2026-12-04 42 → 2027-01-02 41（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7920b1b1ad10` · [字段定义](../../DATASET.md)*
