# shahabahreini/YOLOMatic

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/shahabahreini/YOLOMatic) · [官网](https://shahabahreini.github.io/YOLOMatic/) · 个人维护

**面向 CV 开发者的终端训练工具：从菜单配置、训练并导出视觉模型**

覆盖计算机视觉训练全流程的终端应用：菜单选择模型（YOLO 系列、YOLOX、RF-DETR、SAM 3.1、Detectron2），指向数据集后自动生成适配本机硬件的训练 YAML，执行训练、基准评测与导出部署格式。支持检测、实例/语义分割、姿态与文本提示分割 5 类任务，读取 YOLO 文件夹、COCO JSON、Labelbox 与 Ultralytics NDJSON 四种格式；所有步骤均有可脚本化 CLI 命令与稳定退出码，全流程在本机运行。需 Python 3.12/3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取数据集与硬件后自动生成含 batch size、workers、device 的训练 YAML
- 训练前检查 CUDA/PyTorch 匹配与缺失运行库并提供修复或 CPU 回退
- 12 个 CLI 命令支持脚本化运行于服务器与 CI
- 基准评测输出 mAP、F1、精确率、召回率及含 UMAP 嵌入的 HTML 报告

## 适用场景

- 在本地 GPU 或 Apple Silicon 上训练检测、分割、姿态模型
- 把 Labelbox/Ultralytics NDJSON 标注批量转换为 YOLO/COCO 并做数据集拆分
- 用脚本化命令把训练、导出接入 CI 流水线
- 对比多个 checkpoint 在 mAP 与按目标尺寸排名上的表现

## 场景标签

`目标检测` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: A terminal app for the whole computer-vision training loop. Pick a model from a menu, point it at a dataset, and YO
> L86: `yolomatic` on its own opens the main menu. Each step also has its own command. The scriptable ones take flags and 
> L149: Yes. Training, prediction, export, dataset preparation and uploads all have scriptable commands that take flags an

## 星数曲线

```mermaid
xychart-beta
    title "shahabahreini/YOLOMatic 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `b2a77d964bd6` · [字段定义](../../DATASET.md)*
