# AI-in-Cardiovascular-Medicine/QuadML

⭐ 4 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/AI-in-Cardiovascular-Medicine/QuadML) · [官网](https://ai-cvm.org/quadml/) · 组织维护

**面向研究者的表格数据点选式机器学习全流程框架**

QuadML 将表格数据分析的完整链条（清洗、编码、缺失填补、特征选择、降维、调参、评估、可解释性）整合为 GUI 点选式工作流，覆盖分类、回归、生存分析、聚类四类任务，内置 50 种算法并对所选配置做笛卡尔积式的流水线组合搜索。数据全部在本机运行，输出所有被评估流水线的完整结果表与可复现工件。以 Windows/macOS 打包应用或 Python 3.10–3.12 源码方式提供，依赖版本严格锁定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类任务一站式点选工作流：分类、回归、生存分析、聚类
- 组合流水线搜索：全选项下可达 556,936 种配置并逐项调参
- 防数据泄漏设计：预处理在各 CV 折内重拟合，外部验证冻结
- 可解释性输出：SHAP、LIME、SurvSHAP(t)、PDP/ICE 等

## 适用场景

- 医学研究中在不写代码的情况下跑完表格数据的分类或生存分析
- 敏感数据不出本机的本地化机器学习建模
- 对比数千条流水线的交叉验证结果后再人工选定模型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **QuadML** puts that whole chain into one guided, point-and-click workflow for the four main families of tabular ana
> L18: QuadML runs **entirely on your own computer**, so sensitive data never has to leave the PC. It exposes the **full t
> L100: python src/quadml_entry.py

## 星数曲线

```mermaid
xychart-beta
    title "AI-in-Cardiovascular-Medicine/QuadML 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cb4df9172a42` · [字段定义](../../DATASET.md)*
