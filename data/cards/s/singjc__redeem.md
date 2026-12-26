# singjc/redeem

⭐ 18 · Rust · BSD-3-Clause · 推送 2026-12-25 · [GitHub](https://github.com/singjc/redeem) · 个人维护

**质谱蛋白质组学的深度学习预测库（Rust）**

ReDeeM 是一个面向质谱蛋白质组学的 Rust workspace，提供肽段性质预测（RT、CCS、MS2）与 PSM 重打分的半监督机器学习分类器。包含 CLI、Rust crate 与通过 PyO3 提供的 Python 绑定多个 crate：RT/CCS/MS2 模型兼容 AlphaPeptDeep（CNN-LSTM、CNN-Transformer、BERT）、多任务 Foundation 肽段模型支持 ONNX 导出，以及去 novo 肽段扩散模型与 Percolator 风格重打分。Python 侧通过 pip 安装，默认加载预训练模型，输出 DataFrame。部分 crate 仍在开发中未发布。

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

- 肽段 RT/CCS/MS2 性质预测，提供 CNN-LSTM、CNN-Transformer、BERT 等模型结构
- Python 绑定（PyO3）与 CLI 两种使用方式，默认加载预训练模型
- Foundation 模型支持多任务预测与 ONNX 导出
- 半监督 PSM 重打分（线性 SVM，Percolator 风格）

## 适用场景

- 预测肽段的保留时间、CCS 与 MS2 谱图
- 对搜索引擎产生的 PSM 做半监督重打分
- 在 Rust 项目中集成肽段性质预测能力

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: ReDeeM is a Rust workspace for mass spectrometry proteomics, providing deep learning models for peptide property pr
> L17: |`redeem-properties`|Peptide property prediction (RT, CCS, MS2); re-exports `redeem-peptdeep` and `redeem-foundatio

## 星数曲线

```mermaid
xychart-beta
    title "singjc/redeem 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `08dd2ea37e6a` · [字段定义](../../DATASET.md)*
