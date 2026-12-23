# Donbas-Solutions/yp-biotech-omics-hackhaton

⭐ 3 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Donbas-Solutions/yp-biotech-omics-hackhaton) · 组织维护

**科研竞赛模型：预测 RNA 序列在三种细胞中的 IRES 活性**

KSE Winter Omics Hackathon 2026 YP Biotech 赛道的参赛项目，对 300–1,000 nt 的序列输出其在肌管、CD8+ T 细胞和肝细胞中相对脊髓灰质炎病毒 IRES 的活性比值。采用 kernel/pool stack、tree heads 与 LightGBM heads 三模型两步融合加校准的集成结构，特征包含 ViennaRNA 折叠能量与组合/模体统计；以嵌套交叉验证按身份簇分组评估。需 Conda 环境与主办方训练表；仓库仅提交最终集成模型文件，macOS 与 Linux 结果约有 0.1 分差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模型两步融合集成：kernel/pool stack、tree heads、LightGBM heads
- ViennaRNA 最小自由能、配分函数、碱基对概率等 RNA 结构特征
- 按身份簇分组的嵌套交叉验证与固定阈值官方评分
- 提交 CSV 契约检查脚本与仓库守卫防止数据/模型入库

## 适用场景

- 为环状 RNA 候选序列批量预测三种细胞类型的 IRES 活性
- 复现比赛本地评估与提交文件生成
- 参考 assay 背景水平建模与集成校准的实现方式

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Predicts how strongly an RNA sequence works as an IRES in three human cell types.**
> L7: For a sequence of 300 to 1,000 nt, the model returns its activity relative to the poliovirus IRES
> L29: |**Ensemble of three models**|A kernel/pool stack, tree heads and LightGBM heads are blended 50/50 in two steps on 

## 星数曲线

```mermaid
xychart-beta
    title "Donbas-Solutions/yp-biotech-omics-hackhaton 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `88c56abfdcf9` · [字段定义](../../DATASET.md)*
