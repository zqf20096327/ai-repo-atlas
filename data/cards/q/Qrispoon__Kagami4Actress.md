# Qrispoon/Kagami4Actress

⭐ 3 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Qrispoon/Kagami4Actress) · 个人维护 · 中文 README

**离线毫秒级女优人脸识别桌面工具，截图本地识人不上传**

基于 AdaFace (IR-101) 与 Sub-center AdaFace 训练的人脸识别模型，导出 FP16 ONNX 并配合 FAISS 向量底库（809 位目标 / 2,785 条分级原型向量），封装为 PySide6 桌面端：截图或拖入图片后本地离线识别身份，支持三段式阈值开集拒识（绿锁定/黄复核/红拒识）、零重训增量扩库脚本、视频鲁棒增强与 Margin 联合打分。开源源码、训练配置与 Colab 训练 Notebook；训练集与测试集不公开，权重经 GitHub Releases 分发，需自备 Python 3.10 + CUDA 12.4 环境并下载 ONNX 权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图/拖拽本地离线识别，宣称稳态 14.73 ms（RTX 3080 Ti 实测）
- 809 位分级向量底库 + Top-1/Top-2 Margin 三段式开集拒识
- 零重训增量扩库（scripts/05_add_teacher.py），可新增/补图/回滚
- 提供 v1/v2 训练配置、Colab L4 Notebook 与 22 组消融实验台账

## 适用场景

- 刷视频/看图时对截图本地一键识人，全程不上传图片
- 对模糊、水印、薄码、美颜等劣化图片做识别
- 向底库新增第 810+ 位目标而无需重新训练
- 复现训练流程或参考其消融实验方法

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **IN A WORD**：截图或拖入图片，14.7 ms 本地离线认出是谁；支持模糊、水印、薄码、美颜、跨年代和未知人物拒识。
> L23: 这是一个基于 **AdaFace (IR-101) + Sub-center AdaFace** 打造的离线、毫秒级、抗模糊 / 抗跨年代 / 抗妆造变化的女优人脸识别模型，导出为 **FP16 ONNX + FAISS** 向量
> L40:  - 引入 **Top-1 / Top-2 Margin 联合得分** `S = top1_sim + α × (top1_sim - top2_sim)` 配合三段式阈值（绿灯自动锁定 / 黄灯人工复核 / 红灯未知拒识），在 

## 星数曲线

```mermaid
xychart-beta
    title "Qrispoon/Kagami4Actress 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `14f1a203a4db` · [字段定义](../../DATASET.md)*
