# 3R3BOS/ComfyUI-3R3BOS-Pack

⭐ 10 · JavaScript · MIT · 推送 2026-07-19 · [GitHub](https://github.com/3R3BOS/ComfyUI-3R3BOS-Pack) · 个人维护

**ComfyUI 工作流控制与可视化自定义节点包**

面向 ComfyUI 用户（生成图像/视频工作流）的四个自定义节点集合：Prompt Selector 提供画布内提示词与 LoRA 触发词数据库管理；Batch Selector 在批次生成后暂停供人工挑选候选图；Image Comparer Slider 提供同步缩放平移的图像对比；Aspect Ratio Master 按各模型架构的 latent 通道数与 VAE 压缩系数计算分辨率。安装方式含 ComfyUI Manager、comfy-cli 与手动 git clone；提示词数据保存在节点目录的本地 JSON 文件中，README 提示更新前需备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt Selector：画布内建的提示词/LoRA 触发词数据库编辑器
- Batch Selector：暂停工作流并人工筛选批次图像，仅传递选中项
- Image Comparer：同步缩放平移的 A/B 对比滑块，支持自动循环播放
- Aspect Ratio Master：按架构输出正确 latent 通道数（4/12/16/32/128ch）

## 适用场景

- 批量出图时人工挑选最佳候选再进后续节点
- 对比不同 Checkpoint/LoRA/放大前后的效果
- 为 Flux、SDXL、Wan Video 等模型选择符合 VAE 要求的分辨率
- 在 ComfyUI 内管理个人提示词库与 LoRA 触发词

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: **The essential toolkit to master control, prompting, and visualization in your ComfyUI workflows.**
> L10: Created to simplify complex interactions, this **evolving suite** brings professional "Human-in-the-Loop" tools, dy
> L92: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "3R3BOS/ComfyUI-3R3BOS-Pack 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc0dd83fe7d1` · [字段定义](../../DATASET.md)*
