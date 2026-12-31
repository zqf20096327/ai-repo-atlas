# tanmay-madan/DocTamper-AI

⭐ 20 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tanmay-madan/DocTamper-AI) · [官网](https://github.com/tanmay-madan/DocTamper-AI/releases/tag/v1.0) · 个人维护

**文档伪造检测工具：上传扫描件或 PDF，输出篡改判定与像素级定位图**

基于 PyTorch 的文档取证项目：上传扫描件、照片或 PDF 页面后输出整页判定（Suspicious / No evidence of tampering）以及像素掩码、概率热图与叠加图，标示被编辑区域。主模型为 ResNet-34 U-Net，5 通道输入（RGB 加两张 JPEG 重压缩误差图），页面切分为 256×256 图块判定；另配 CASIA 双流 CNN 作为辅助证据。在 DocTamper 留出测试集（30,000 张）上报告 91.06% Dice、98.40% 判定准确率。提供 Streamlit 应用、PDF/JSON 报告、Docker 镜像与 66 项测试。限制：评分基于合成篡改数据，数字原生文件可能误报，定位为决策支持而非法律取证证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ResNet-34 U-Net 5 通道输入（RGB + JPEG 重压缩误差图）输出像素级篡改掩码
- 整页判定头 + 图块机制，一个被标记图块即判整页 Suspicious
- 附 CASIA 双流 CNN（RGB + Error Level Analysis）作为辅助证据
- 文档类型筛查与无 JPEG 历史输入的低置信度警告

## 适用场景

- 上传扫描文档或照片，检查是否存在篡改痕迹并查看编辑区域定位
- 对可疑 PDF 页面做初步筛查，获得判定报告
- 在 Kaggle T4 上复现训练与评测流程

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10:  Upload a scanned document, photo or PDF page and get a verdict and a pixel map of the edited regions.
> L22: |**Model**|ResNet-34 U-Net with a 5-channel input (RGB + two JPEG recompression-error maps) and a patch verdict hea

## 星数曲线

```mermaid
xychart-beta
    title "tanmay-madan/DocTamper-AI 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 21
    line [6, 5, 6, 20, 20]
```

2026-12-10 6 → 2026-12-31 20（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `1e6849c04406` · [字段定义](../../DATASET.md)*
