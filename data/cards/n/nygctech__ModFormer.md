# nygctech/ModFormer

⭐ 3 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/nygctech/ModFormer) · [官网](https://doi.org/10.64898/2026.11.23.768611) · 组织维护

**面向科研人员的转录组范围 A-to-I RNA 编辑位点预测模型**

以结构感知方式预测转录本上每个腺苷的 A-to-I RNA 编辑率：转录本由 RiNALMo 嵌入序列，由 ViennaRNA 折叠得到配对信息，经 24 个 Pairformer 块输出每个腺苷的预测编辑率与 edit_score。提供 CLI（modformer 命令）与 Python API 两种使用方式，权重与训练数据发布于 Zenodo，另附论文图表复现 notebook。要求 Linux 或 Apple Silicon Mac、Python 3.10–3.14；GPU 构建需单独安装；权重与数据采用 CC BY-NC 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对每个腺苷输出 predicted_rate 与 edit_score
- RiNALMo 序列嵌入 + ViennaRNA 配对信息双输入
- 提供 CLI 交互模式与 Python predict 接口
- 权重、训练数据与图表复现 notebook 公开

## 适用场景

- 给定基因名、序列或 FASTA 文件预测 RNA 编辑位点
- 在共享 GPU 服务器上批量预测转录本编辑率
- 复现论文中的图表结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A transcript is embedded by RiNALMo and folded by ViennaRNA; a 64-nt anchor and its pairing partner enter ModFormer 
> L36: table = modformer.predict(sequence)            # one row per adenosine

## 星数曲线

```mermaid
xychart-beta
    title "nygctech/ModFormer 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1895f1b992b1` · [字段定义](../../DATASET.md)*
