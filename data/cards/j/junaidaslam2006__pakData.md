# junaidaslam2006/pakData

⭐ 28 · Jupyter Notebook · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/junaidaslam2006/pakData) · 个人维护

**给巴基斯坦学生与研究者的 sklearn 风格本地开源数据集包**

打包 33 个巴基斯坦本地的开源数据集（气候、灾害、健康、人口、经济、语言、体育等），每个数据集附带 data card 记录来源、许可证、单位与注意事项。API 仿照 sklearn.datasets：load_pak_* 函数支持 return_X_y、as_frame、target 参数，返回带 DESCR/source/license/version 的 Bunch。数据集内置包内（约 9 MB）支持离线加载，另经 PyPI、Hugging Face、Kaggle 及仓库内 CSV.gz 提供获取；省份列统一命名以便数据集间直接 join。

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

- 33 个数据集按主题分组，均带来源与许可证的 data card
- load_pak_* API 与 sklearn.datasets 用法一致
- 数据内置包内（约 9 MB）可离线加载；语音原始音频单独下载（约 112 MB）
- 省份列统一命名，支持数据集间直接合并

## 适用场景

- 为巴基斯坦相关的 ML 教学提供真实本地数据
- 做空气质量、洪水、登革热等本地课题的数据准备
- 在 Kaggle/Colab 中用 load_dataset 直接读取数据

## 场景标签

 · 领域:机器学习/开放数据

## 证据(README 行号)

> L8: **Real, open, Pakistan-specific datasets for machine learning, loaded the same way as `sklearn.datasets`.**
> L93: 33 datasets, grouped by subject. Each loader's `version` gives its snapshot date (2026.11 or 2026.12).

## 星数曲线

```mermaid
xychart-beta
    title "junaidaslam2006/pakData 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 29
    line [10, 11, 14, 15, 16, 17, 26, 28, 28]
```

2026-12-04 10 → 2027-01-02 28（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `02d97e91c178` · [字段定义](../../DATASET.md)*
