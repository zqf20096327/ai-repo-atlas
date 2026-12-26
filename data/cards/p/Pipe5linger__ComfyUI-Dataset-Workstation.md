# Pipe5linger/ComfyUI-Dataset-Workstation

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) · [官网](https://registry.comfy.org/nodes/comfyui-dataset-workstation) · 个人维护

**为角色 LoRA 数据集构建提供 ComfyUI 节点套件与策展工具**

面向构建角色 LoRA 训练数据集的 ComfyUI 自定义节点套件：包含 8 个节点（2275 姿势矩阵序列器、双通道提示/描述编译器、InsightFace 生物特征剔除门等）、5 层姿势/服装数据集方法论，以及一个 FastAPI 策展工作室（:8886），提供 11 个预置工作流支持 Flux、SDXL、Illustrious、Pony、Z-Image-Turbo 等扩散主干模型。默认 SFW，可选成人内容包通过 civitai.red 分发。安装方式为浅克隆至 ComfyUI custom_nodes 或外部同步。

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

- 2,275 姿势的 5 层确定性矩阵序列器
- CPU InsightFace 生物特征剔除门
- FastAPI 策展工作室带光箱筛选与键盘快捷键
- 11 个用于 Flux/SDXL/Chroma 等的图形验证工作流

## 适用场景

- 生成角色 LoRA 训练数据集
- 筛选并管理生成的数据集图像
- 为角色运行姿势矩阵提示生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: A cross-platform, SFW-by-default ComfyUI custom-node suite, deterministic 5-tier pose/wardrobe matrix (`2,275` autho
> L65: 3. **Dataset Balance & Curation Studio** (`python run_studio.py` / `tools/curation/dataset_450_webui.py`, `http://1

## 星数曲线

```mermaid
xychart-beta
    title "Pipe5linger/ComfyUI-Dataset-Workstation 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-18 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `125c2dd2e022` · [字段定义](../../DATASET.md)*
