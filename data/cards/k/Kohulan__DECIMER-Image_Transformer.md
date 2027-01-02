# Kohulan/DECIMER-Image_Transformer

⭐ 426 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Kohulan/DECIMER-Image_Transformer) · 组织维护

**给化学研究者：从化学结构图片识别生成 SMILES 字符串**

DECIMER 是基于深度学习的化学结构图像识别工具，将印刷或手绘的结构图转换为 SMILES/CXSMILES。DECIMER 3 采用卷积 stem + Vision Transformer 编码器与 Transformer 解码器，经 RDKit 规则后处理输出结果。默认后端 ONNX Runtime 在 CPU 上运行，无需 TensorFlow 或 GPU；可选 PyTorch（支持 NVIDIA GPU）与 TensorFlow（DECIMER 2 模型）后端。模型文件首次调用时从 Zenodo 下载（约 790 MB），SHA-256 校验后缓存本地，支持离线使用。以 pip 包与命令行两种方式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像到 SMILES/CXSMILES 的一行式 API 与命令行（decimer structure.png）
- 默认 ONNX Runtime CPU 运行，无 TensorFlow/GPU/OpenCV 依赖
- 可选 PyTorch/TensorFlow 后端；支持手绘结构与 R-group 标签
- coordinates=True 可返回 2D 原子坐标（MOL block）

## 适用场景

- 从扫描文献或专利图片批量数字化化学结构
- 识别手绘的化学结构图为机器可读 SMILES
- 在无 GPU 的服务器上做结构识别
- 保留 R-group 标签与原子坐标输出 MOL 文件

## 场景标签

`OCR` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  An image-to-text Transformer (convolutional stem + Vision Transformer encoder, Transformer decoder)
> L22: DECIMER (Deep lEarning for Chemical ImagE Recognition) turns an image of a chemical structure into a
> L24: R-group labels. Version 3 brings a new model, DECIMER 3, with the same one-line API as before. It runs on a

## 星数曲线

```mermaid
xychart-beta
    title "Kohulan/DECIMER-Image_Transformer 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 419 --> 427
    line [420, 421, 422, 423, 424, 425, 426, 426]
```

2026-12-03 420 → 2027-01-02 426（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d741233ac894` · [字段定义](../../DATASET.md)*
