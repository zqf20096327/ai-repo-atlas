# Pipe5linger/ComfyUI-Dataset-Workstation

⭐ 21 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Pipe5linger/ComfyUI-Dataset-Workstation) · [官网](https://registry.comfy.org/nodes/comfyui-dataset-workstation) · 个人维护

**为角色 LoRA 数据集构建提供 ComfyUI 节点套件与策展工作台**

一套 ComfyUI 自定义节点与配套策展工具，用于构建角色 LoRA 训练数据集：2,275 个姿势的 5 层矩阵排序器生成提示词与训练 caption，InsightFace（CPU）与 Laplacian 清晰度构成筛选门控，FastAPI Curation Studio（端口 8886）提供缩略图分拣、评分快捷键与 Ollama 视觉 QA。默认 SFW，可通过环境变量开启成人内容包。安装方式为克隆至 ComfyUI custom_nodes 或外部工作区同步，支持 Flux、SDXL、Illustrious、Pony、Z-Image-Turbo 等扩散模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,275 姿势 / 5 层矩阵排序器与双通道提示词/caption 编译器
- InsightFace buffalo_l 生物特征相似度 + Laplacian 清晰度筛选门控
- FastAPI Curation Studio（:8886）提供 K/L/X 快速分拣与 6 面板参考对比
- 10 个经图校验的示例工作流，覆盖 Flux 与 SDXL/Pony/Illustrious 生成

## 适用场景

- 为角色 LoRA 训练批量生成并筛选高质量数据集
- 在 ComfyUI 中按姿势/服装矩阵自动化渲染与 caption 输出
- 用浏览器工作台对生成图片做快速分拣与评分

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L8: A cross-platform, SFW-by-default ComfyUI custom-node suite, deterministic 5-tier pose/wardrobe matrix (`2,275` autho
> L54: 3. **Dataset Balance & Curation Studio** (`python run_studio.py` / `tools/curation/dataset_450_webui.py`, `http://1

## 星数曲线

```mermaid
xychart-beta
    title "Pipe5linger/ComfyUI-Dataset-Workstation 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-18 19 → 2026-12-22 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f51c88772109` · [字段定义](../../DATASET.md)*
