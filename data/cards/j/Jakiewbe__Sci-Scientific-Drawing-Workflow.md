# Jakiewbe/Sci-Scientific-Drawing-Workflow

⭐ 8 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jakiewbe/Sci-Scientific-Drawing-Workflow) · 个人维护 · 中文 README

**给 AI coding agent 用的端到端科研绘图与出版交付工具**

以 Python 包和 MCP 服务形式提供的科研绘图工作流：从自然语言需求生成 2D/2.5D/3D 底图与坐标锚点，在 free_canvas 上合成原生可编辑 SVG/PPTX，经 deliver --strict 校验五格式交付；已成品可用 review 命令体检 PPI、字体与位图风险。核心包不依赖 scipy/trimesh/Blender，3D 渲染需可选安装 Blender 4.3+，缺 Blender 时返回 BACKEND_UNAVAILABLE 阻断而非降级。提供 core/full 两档 MCP 工具集与 11 个 Agent Skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务提供 8 核心或 28 全量工具与 11 个 Agent Skills
- 三层可编辑契约区分原生对象、SVG 面板与 3D 渲染面板
- PPTX 双向 sync 回写锚点偏移并原子重建五格式
- 沙箱 Chromium CDP 真机字形碰撞审计拦截越界与遮挡

## 适用场景

- 让 Claude 类 coding agent 按期刊规范生成可编辑论文插图
- 已有 PPTX 草稿或成品图时做字体、PPI 与位图风险体检
- 化学式上下标与中英双字体在 SVG/PPTX 中保持一致排版

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: SciDrawing — AI Coding Agent 端到端科研绘图与严格出版交付框架
> L123: - **MCP 与技能体系**：`scidrawing-mcp`（兼容别名 `sci-fig-mcp`）提供 `--profile core`（8 核心工具：`probe`、`list_models`、`figure_init`
> L124: - **可选 L3 内置积木（已冻结，仅修 bug）**：18 种内置模型、42 个二维原语、15 种布局（含 `free_canvas`）与 7 种期刊风格按需组合，不强套外部原创图。

## 星数曲线

```mermaid
xychart-beta
    title "Jakiewbe/Sci-Scientific-Drawing-Workflow 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2027-01-01 8 → 2027-01-02 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1fdcf5bc913c` · [字段定义](../../DATASET.md)*
