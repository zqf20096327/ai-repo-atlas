# BojarLab/glycowork

⭐ 106 · Jupyter Notebook · MIT · 推送 2026-11-27 · [GitHub](https://github.com/BojarLab/glycowork) · [官网](https://Bojarlab.github.io/glycowork) · 组织维护

**糖链数据科学 Python 包：解析、分析糖链及其生物学角色**

面向糖组学研究的 Python 数据科学包：读取并规范化 17 种以上糖链文本表示（IUPAC、GlycoCT、WURCS、SMILES、GlyTouCan ID 等），将糖链建模为有向图，提供子图同构 motif 搜索与糖链正则表达式引擎；内置约 50,500 条带物种/组织/疾病标注的糖链序列、79 万余条蛋白-糖链结合数据及 82 个分析就绪数据集；附五个预训练深度学习模型（SweetNet、GIFFLAR、LectinOracle 等）与 SNFG 出版级绘图。通过 pip 安装，另提供桌面程序与 Web 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17+ 种糖链格式统一读取与导出，无需额外解析器
- 图原生表示：带通配符的子图同构 motif 搜索与糖链正则引擎
- 内置 50,461 条糖链序列与 >790,000 条蛋白-糖链结合数据
- 五个预训练模型可做结合特异性、物种预测等推理

## 适用场景

- 对糖组学/糖蛋白组学数据做差异表达与统计分析
- 将多种格式的糖链序列统一转换并绘制 SNFG 结构图
- 用预训练模型预测蛋白的糖链结合特异性或糖链来源物种
- 从质谱 m/z 推导糖链组成与候选结构

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L45:  lectin-array datasets, and five pretrained deep learning models.
> L139: Five trained deep learning models are one `prep_model` call away:
> L20: `glycowork` is the Python package for glycan data science. Glycans are

## 星数曲线

```mermaid
xychart-beta
    title "BojarLab/glycowork 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-26", "2026-11-28"]
    y-axis "stars" 102 --> 107
    line [103, 104, 103, 104, 105, 106, 106]
```

2026-10-26 103 → 2026-11-28 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `600812394e54` · [字段定义](../../DATASET.md)*
