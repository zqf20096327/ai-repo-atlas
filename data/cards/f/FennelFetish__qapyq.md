# FennelFetish/qapyq

⭐ 166 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/FennelFetish/qapyq) · 个人维护

**AI 辅助的图像/视频数据集标注桌面工具：打标、裁剪、遮罩**

基于 Qt 的桌面应用，面向大规模图像/视频数据集的训练数据准备：提供媒体浏览、图像/遮罩编辑、手动与自动打标、批量处理、统计过滤等功能。AI 部分支持本地或 SSH 远程推理，可运行打标（JoyTag/WD）、图说（Florence-2/InternVL/Qwen-VL 等）、遮罩（YOLO/SAM3/RMBG-2.0）、放大（spandrel 后端）与嵌入（CLIP/SigLIP）模型，含 GPU 加速、NF4/INT8 量化与独立推理子进程。需 Python 3.10+，通过脚本安装到虚拟环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 JoyTag/WD 打标、Florence-2/InternVL/Qwen-VL 等图说模型、SAM3/YOLO/RMBG-2.0 遮罩模型
- 本地及多台远程机器 SSH 推理，独立子进程隔离崩溃并清理 VRAM
- 支持 GGUF 格式模型与 NF4/INT8 即时量化
- 批量打标、批量遮罩与宏录制，可处理百万级文件

## 适用场景

- 为 LoRA/扩散模型微调准备图像与视频数据集
- 批量生成和编辑图片标签与句子级图说
- 用检测与分割模型半自动生成训练用遮罩
- 整理、过滤大型图片数据集并导出统计

## 场景标签

`图像视频处理` `目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: **AI-assisted media curator for large image/video datasets. Streamlined captioning, cropping, masking for LoRA/diffu
> L75: - **🔮 AI Assistance**:
> L79:  - Run inference locally and/or on multiple remote machines over SSH ?

## 星数曲线

```mermaid
xychart-beta
    title "FennelFetish/qapyq 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-03", "2026-12-19"]
    y-axis "stars" 162 --> 167
    line [163, 164, 166, 166]
```

2026-11-20 163 → 2026-12-19 166（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `92a62a9b917b` · [字段定义](../../DATASET.md)*
