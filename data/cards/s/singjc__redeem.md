# singjc/redeem

⭐ 18 · Rust · BSD-3-Clause · 推送 2026-12-27 · [GitHub](https://github.com/singjc/redeem) · 个人维护

**质谱蛋白质组学的深度学习预测与重打分 Rust 工作区**

ReDeeM 是面向质谱蛋白质组学的 Rust workspace，包含多个 crate：肽段性质预测（RT、CCS、MS2）支持 CNN-LSTM、CNN-Transformer、BERT 等架构，并兼容 AlphaPeptDeep 模型；Foundation 基础肽段模型支持多任务预测与 ONNX 导出；另有半监督 PSM 重打分（内置 Percolator 及可扩展的 Learner 路径）、条件扩散 de novo 肽段生成模型等。通过 crates.io 提供 Rust crate，通过 PyPI 提供 Python 绑定（PyO3），CLI 二进制与 Docker 构建随 release 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 肽段 RT/CCS/MS2 性质预测，含 CNN-LSTM、CNN-Transformer、BERT 架构
- 半监督 PSM 重打分，内置 Percolator 与通用 Learner 路径（LDA 等）
- Foundation 模型支持多任务预测与 ONNX 导出
- Python 绑定通过 PyPI 分发，默认加载预训练模型

## 适用场景

- 预测肽段的保留时间、CCS 与 MS2 谱图
- 对搜库得到的 PSM 做半监督重打分
- 将训练好的模型导出为 ONNX 复用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: ReDeeM is a Rust workspace for mass spectrometry proteomics, providing deep learning models for peptide property pr
> L17: |`redeem-properties`|Peptide property prediction (RT, CCS, MS2); re-exports `redeem-peptdeep` and `redeem-foundatio
> L20: |`redeem-foundation`|Foundation peptide model: multi-task prediction, identification, ONNX export|Crates.io|README 

## 星数曲线

```mermaid
xychart-beta
    title "singjc/redeem 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-30 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `98097a65bb33` · [字段定义](../../DATASET.md)*
