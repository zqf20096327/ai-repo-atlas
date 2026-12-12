# Dsadd4/UltraMS

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Dsadd4/UltraMS) · [官网](https://pypi.org/project/ultrams/) · 组织维护

**代谢组学研究者：将 MS/MS 谱嵌入、检索与微调的预训练模型库**

提供约 2 亿参数 transformer 编码器的预训练权重（基于 GNPS/MassIVE 的 1.6 亿条实验 MS/MS 谱训练），可将串联质谱转为嵌入向量、执行谱图对比搜索，或用 PyTorch 对测得属性做回归微调。以 pip 包发布推理代码，训练代码单独安装；含 CLI、notebook 教程与基准复现代码。权重从 Hugging Face 下载；支持 MGF/mzML 输入（mzML 需额外安装 io 扩展）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个预训练 checkpoint：unsupervised、MoNA contrastive、search（各约 0.8 GB）
- 谱嵌入、谱-谱对比搜索、PyTorch 回归微调三类任务路径
- 读取 MGF 与 .mgf.gz，io 扩展支持 mzML
- 附带预训练语料 UltraMSdata（1.6 亿谱、816 个 Parquet 分片）与基准数据集 DOI

## 适用场景

- 把质谱文件批量转成嵌入向量
- 在测得属性的光谱上微调编码器做回归
- 用 search checkpoint 做分子鉴定/谱库检索
- 复现论文基准或从头预训练

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L10: **Pretrained models for tandem mass spectra.** Turn MS/MS spectra into embeddings, compare spectra, or fine-tune th
> L45: model = UltraMS.from_pretrained("unsupervised")

## 星数曲线

```mermaid
xychart-beta
    title "Dsadd4/UltraMS 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7fa80e4e3ff6` · [字段定义](../../DATASET.md)*
