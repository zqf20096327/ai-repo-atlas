# junaidaslam2006/pakData

⭐ 17 · Jupyter Notebook · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/junaidaslam2006/pakData) · 个人维护

**巴基斯坦本地开源 ML 数据集库，兼容 scikit-learn API**

打包 8 个巴基斯坦相关的真实公开数据集（天气、空气质量、2023 数字人口普查、作物产量、地震、2022 洪水、经济指标、城市点位），通过 `load_pak_*` 加载函数暴露，API 与 sklearn.datasets 一致（return_X_y/as_frame/target 参数、Bunch 返回结构）。每个数据集附带 data card，写明来源、许可、单位与注意事项，并提供各数据集的重建脚本。数据随包分发（约 2.8 MB）可离线加载，同时发布到 Hugging Face、Kaggle 与 OpenML。代码 MIT 许可，各数据文件保留其源许可；README 明确说明天气/空气质量为再分析模型数据等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个真实公开数据集随包分发（约 2.8 MB），可离线加载
- API 与 sklearn.datasets.load_* 一致，含 return_X_y/as_frame/target
- 每个数据集附 data card（来源、许可、单位、注意事项、建议任务）
- 多渠道分发：PyPI、Hugging Face、Kaggle、OpenML、仓库 CSV.gz

## 适用场景

- 教学中用本地真实数据替代 Boston housing 等经典示例数据集
- 训练巴基斯坦天气/空气质量/人口普查相关的回归或分类模型
- 在 R、Julia、Weka 等非 Python 工具中通过 OpenML 使用这些数据集

## 场景标签

 · 领域:机器学习数据集

## 证据(README 行号)

> L8: **Real, open, Pakistan-specific datasets for machine learning, loaded the same way as `sklearn.datasets`.**
> L21: Every value comes from a named public source, nothing is synthetic or AI-generated, and every dataset
> L104: |`as_frame`|`"auto"`|`True` gives pandas, `False` gives numpy, `"auto"` gives pandas when a feature is text/catego

## 星数曲线

```mermaid
xychart-beta
    title "junaidaslam2006/pakData 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 18
    line [10, 11, 14, 15, 16, 17, 17]
```

2026-12-03 10 → 2026-12-23 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0c78a7bdef39` · [字段定义](../../DATASET.md)*
