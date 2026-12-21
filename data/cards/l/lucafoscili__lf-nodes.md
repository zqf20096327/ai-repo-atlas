# lucafoscili/lf-nodes

⭐ 36 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/lucafoscili/lf-nodes) · 个人维护

**ComfyUI 自定义节点套件：交互式图像编辑、LLM 聊天与 JSON 等工具**

面向 ComfyUI 的自定义节点套件，以提升交互体验为目标，前端基于 Stencil.js 的 LF Widgets webcomponents 库构建。节点覆盖分析、配置、滤镜、图像处理、JSON、LLM 对话、逻辑控制、区域选择、视觉小说叙事图等类别；LLM 节点通过 OpenAI 兼容端点连接本地运行的模型（README 称经 Koboldcpp 测试）。安装支持 ComfyUI Manager 或手动解压/克隆，前端已预编译，重建才需 Node.js。Workflow Runner 默认关闭，需环境变量启用并配置鉴权。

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

- 客户端 LLM 聊天节点，连接本地 OpenAI 兼容端点并管理角色
- 图像加载与编辑节点，支持 inpainting、饱和度/亮度/对比度调整
- 原语数据类型的 history 功能与 JSON 操作/展示节点
- Workflow Runner 迷你应用，默认关闭、需环境变量与鉴权配置启用

## 适用场景

- 在 ComfyUI 工作流中途对图像进行 inpaint 等交互式编辑
- 在 ComfyUI 内与本地运行的 LLM 对话
- 为复杂工作流追踪 checkpoint/LoRA 使用情况与图像直方图
- 编写与预览确定性的视觉小说叙事图

## 场景标签

`图像生成` `图像视频处理` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A suite of custom nodes for ComfyUI aimed at enhancing user experience with more interactive and visually engaging 
> L26: - **LLM nodes**: Interface with locally running LLMs, like the Messenger node, which also manages characters.
> L229: The LLM nodes were tested with Koboldcpp, but any Open AI-compatible endpoint that does not require authentication

## 星数曲线

```mermaid
xychart-beta
    title "lucafoscili/lf-nodes 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-22 36 → 2026-12-21 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48f8b5a03139` · [字段定义](../../DATASET.md)*
