# sn0w12/ComfyUI-Sn0w-Scripts

⭐ 19 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/sn0w12/ComfyUI-Sn0w-Scripts) · 个人维护

**ComfyUI 的 LoRA 管理与工作流增强节点集合**

作为 ComfyUI 的 custom_nodes 扩展，提供 LoRA 管理与图像生成相关节点：自定义 LoRA 加载器（按文件夹路径与标签自动加载）、收藏与排序、按提示词相似度动态应用 LoRA 的 Load Lora Folder、批量测试 LoRA 的 Lora Tester/Selector/Stacker、角色选择与提示词注入、提示词合并与简化，以及支持自定义调度器的 KSampler。需先安装 ComfyUI，通过 git clone 或 ComfyUI-Manager 安装；自定义 LoRA 路径需在 extra_model_paths.yaml 中配置，且 LoRA 文件名需与标签接近才能被自动匹配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按标签相似度自动加载 LoRA 的 Load Lora Folder 节点（含子文件夹数量与排除规则）
- Lora Tester/Selector/Stacker 组合批量生成测试图像
- 可在 src/custom_schedulers 中编写自定义调度器并注册为节点
- 角色选择器与提示词注入节点，支持 custom_characters.json 扩展

## 适用场景

- 为大量 LoRA 建立分类加载器并按标签自动挂载
- 批量测试多个 LoRA 的出图效果
- 给提示词注入角色描述并简化冗余标签

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: This extension contains a collection of nodes and improvements created for lora management and general quality of li
> L147: > Ksampler with more settings and optional inputs. Support for custom schedulers
> L193: > Dynamically applies Lora models based on similarity to a provided prompt.

## 星数曲线

```mermaid
xychart-beta
    title "sn0w12/ComfyUI-Sn0w-Scripts 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-22 18 → 2026-12-21 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b9148985351a` · [字段定义](../../DATASET.md)*
