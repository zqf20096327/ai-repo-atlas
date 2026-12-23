# jammyfu/ComfyUI_PaintingCoderUtils

⭐ 18 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/jammyfu/ComfyUI_PaintingCoderUtils) · [官网](https://jammyfu.github.io/ComfyUI_PaintingCoderUtils/) · 个人维护

**为 ComfyUI 提供尺寸/文本/遮罩/切换等工具节点包**

面向 ComfyUI 用户的自定义节点集合，注册 20 个节点类，覆盖图像分辨率调整、图像/latent 尺寸创建、图像与遮罩组合与预览、文本清理与合并、工作流取值路由（image/text/mask/latent switch）、URL 图像加载与 Base64 编码等。以 git clone 到 custom_nodes 目录方式安装，依赖 NumPy、Pillow、Torch 与 Gradio；v0.3.0 有命名空间变更，旧工作流需用附带的本地修复工具迁移。MIT 许可，含 Flux 工作流示例但不捆绑所需节点与模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 20 个节点类，覆盖尺寸/文本/遮罩/切换等任务
- 提供可复用的工作流示例（含 Flux workflow JSON）
- 附本地工作流修复工具，应对 v0.3.0 命名空间迁移
- README 提供多语言文档入口

## 适用场景

- 在不重建工作流的前提下调整图像分辨率
- 清理和组合工作流中的文本节点输出
- 预览遮罩与组合图像/latent 通道
- 迁移因命名空间变更而失效的旧工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI nodes for image sizing, text cleanup, masks and workflow repair. Choose a task below, then open the original
> L24: ## Install in your ComfyUI environment

## 星数曲线

```mermaid
xychart-beta
    title "jammyfu/ComfyUI_PaintingCoderUtils 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `478da5903c1e` · [字段定义](../../DATASET.md)*
