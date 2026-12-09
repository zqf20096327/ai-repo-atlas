# lucafoscili/lf-nodes

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lucafoscili/lf-nodes) · 个人维护

**ComfyUI 交互体验增强自定义节点套件**

面向 ComfyUI 的自定义节点集合，覆盖分析、图像操作、JSON 处理、LLM 对话、视觉小说节点等十余类，前端基于 Stencil.js 的 webcomponents 库构建。包含流程中图像编辑节点（inpainting、饱和度/亮度/对比度调整）、带历史记录的原语节点、CivitAI 元数据管理与可选的 Workflow Runner 迷你应用（默认关闭，需环境变量启用）。通过 ComfyUI Manager 或手动安装，需自行安装 Python 依赖；LLM 节点连接本地 OpenAI 兼容端点，测试于 Koboldcpp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端 LLM 对话节点（Messenger），可管理角色，连接本地 OpenAI 兼容端点
- 图像加载与编辑节点支持 inpainting、饱和度/亮度/对比度等交互式调整
- 原语节点提供历史记录，含 CivitAI 元数据获取与保存
- 可选 Workflow Runner 迷你应用，支持注册外部工作流目录与结构预检脚本

## 适用场景

- 在 ComfyUI 工作流中途交互式编辑图像
- 在工作流中调用本地运行的 LLM 进行对话
- 追踪 checkpoint/LoRA 使用情况与图像直方图
- 编写并预检确定性视觉小说叙事图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: A suite of custom nodes for ComfyUI aimed at enhancing user experience with more interactive and visually engaging 
> L26: - **LLM nodes**: Interface with locally running LLMs, like the Messenger node, which also manages characters.

## 星数曲线

```mermaid
xychart-beta
    title "lucafoscili/lf-nodes 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-10 36 → 2026-12-09 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6ad66da6e31b` · [字段定义](../../DATASET.md)*
