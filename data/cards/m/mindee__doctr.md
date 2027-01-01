# mindee/doctr

⭐ 6,482 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/mindee/doctr) · [官网](https://mindee.github.io/doctr/) · 组织维护

**开发者的深度学习 OCR 库：定位并识别文档文本**

基于 PyTorch 的 OCR 库，采用两阶段流水线（文本检测+文本识别）解析 PDF 与图像中的文字，可选布局检测（Title/Table/Page-header 等区域）、表格结构重建、公式转 LaTeX，并支持 KIE 多类别检测预测器与旋转文档处理。预置 DBNet、CRNN、PARSeq 等多种论文架构。以 pip 包分发，提供 Docker 镜像（GPU 基于 CUDA 12.2）、Streamlit 演示、FastAPI 模板与 Jupyter 示例，由 t2k GmbH 维护并围绕它提供商业服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 OCR 流水线：文本检测+识别，检测/识别架构可分别选择
- 可选布局检测、表格结构重建与公式转 LaTeX 输出
- KIE 预测器支持多类别检测的端到端流水线
- 提供 pypi 安装、Docker GPU 镜像与 FastAPI 部署模板

## 适用场景

- 从 PDF 或图片中提取结构化文字与 JSON 导出
- 文档表格重建与公式识别转 LaTeX
- 搭建文档解析 REST API 服务

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: End-to-End OCR is achieved in docTR using a two-stage approach: text detection (localizing words), then text recogn
> L146: pip install python-doctr

## 星数曲线

```mermaid
xychart-beta
    title "mindee/doctr 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6442 --> 6485
    line [6445, 6447, 6449, 6450, 6451, 6455, 6457, 6458, 6462, 6466, 6470, 6473, 6474, 6475, 6478, 6477, 6480, 6481, 6480, 6482, 6482]
```

2026-12-02 6,445 → 2027-01-01 6,482（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `68c649378b3d` · [字段定义](../../DATASET.md)*
