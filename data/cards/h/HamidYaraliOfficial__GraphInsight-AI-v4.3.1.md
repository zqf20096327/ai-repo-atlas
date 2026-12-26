# HamidYaraliOfficial/GraphInsight-AI-v4.3.1

⭐ 3 · Python · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/HamidYaraliOfficial/GraphInsight-AI-v4.3.1) · 个人维护 · 中文 README

**从科研图表图片提取数据并做数学建模与统计分析的桌面工具**

GraphInsight AI 将科研论文中的图表图像转换为可复用的数值数据：支持 PNG/JPG/TIFF/SVG/PDF 等输入，经预处理、坐标轴标定（线性/对数）、按颜色分离曲线、中心线跟踪完成数字化，随后提供 13 类模型拟合（AICc 选模）、微积分（导数/积分）与统计描述，并输出带实时公式的 Excel、Word、PDF、JSON 等格式。核心原则是不臆造数值，缺失的轴标题记为 Unknown，每个数字附出处与置信度。面向需要从已发表图表恢复原始数据的研究人员，提供 Windows/Linux/macOS 安装脚本与 28 项自动化测试。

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

- 图表图像→数值数据的多阶段提取管线（标定、曲线分离、中心线跟踪）
- 13 类模型拟合 + 导数/积分/统计，AICc 与交叉验证选模
- Excel 导出含实时公式，每个数值附出处与置信度
- 波斯语/英语/中文三语界面，RTL/LTR 自动切换

## 适用场景

- 把论文里的曲线图恢复成可分析的数据点
- 对提取的数据做拟合、求导、积分与统计比较
- 从发表文献的图表中批量提取曲线数据用于对比研究

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L46: GraphInsight AI turns an **image of a chart** into **numbers you can use in research**:
> L52: |Structure detection|plot area, axes, frame, grid lines, ticks, multi-panel figures, secondary Y axis, legend|
> L63: **Core principle:** everything recoverable from the image is extracted; everything that is not is

## 星数曲线

```mermaid
xychart-beta
    title "HamidYaraliOfficial/GraphInsight-AI-v4.3.1 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `19c84438d524` · [字段定义](../../DATASET.md)*
