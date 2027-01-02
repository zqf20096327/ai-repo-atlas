# Pipe5linger/ComfyUI-Dataset-Workstation

⭐ 23 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) · [官网](https://registry.comfy.org/nodes/comfyui-dataset-workstation) · 个人维护

**为角色 LoRA 训练提供姿态矩阵数据集生成与筛选的 ComfyUI 节点套件**

面向 ComfyUI 的自定义节点套件，将角色 LoRA 数据集构建拆分为生成、筛选、标注三个阶段：内置 5 层 65 槽位姿态矩阵序列器（合计 2,275 个姿态）与 270 套服装池，双通道输出扩散提示词与正则分离的 .txt 训练标注；筛选环节使用 InsightFace buffalo_l（CPUExecutionProvider）做人脸相似度门控与 Laplacian 方差清晰度剔除；另附 FastAPI Curation Studio（:8886 端口）提供快速筛选、对比审阅与后台 QA。仓库默认 SFW，成人内容包经 civitai.red 单独分发。安装方式为浅克隆进 ComfyUI custom_nodes 目录，支持 Flux、SDXL、Illustrious、Pony、Z-Image-Turbo 等扩散底模。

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

- 5 层 65 槽位姿态矩阵序列器，生成 2,275 个姿态的数据集序列
- InsightFace buffalo_l 生物特征门控（默认相似度阈值 0.65）与清晰度剔除
- 8 个图校验的 ComfyUI 工作流模板，覆盖 Flux/SDXL/Chroma 等数据集生成
- FastAPI Curation Studio 提供键盘快速筛选、SQLite WAL 清单与后台 QA

## 适用场景

- 为角色 LoRA 训练批量生成结构化姿态数据集
- 按人脸相似度与清晰度门槛批量剔除不合格渲染图
- 在 ComfyUI 中切换 Flux、SDXL 等底模生成训练图
- 用 Studio 界面做图片保留/剔除的人工快速分诊

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: A cross-platform, SFW-by-default ComfyUI custom-node suite, deterministic 5-tier pose/wardrobe matrix (`2,275` autho
> L56: The workstation separates **generation**, **curation**, and **captioning** into clean, deterministic stages:
> L73: 3. **Dataset Balance & Curation Studio** (`python run_studio.py` / `tools/curation/dataset_450_webui.py`, `http://1

## 星数曲线

```mermaid
xychart-beta
    title "Pipe5linger/ComfyUI-Dataset-Workstation 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2027-01-02"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-18 19 → 2027-01-02 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5490b3f26964` · [字段定义](../../DATASET.md)*
