# rifqiharrys/sdb_gui

⭐ 53 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rifqiharrys/sdb_gui) · 个人维护

**无编程基础者用卫星影像预测水深的图形界面工具**

基于 Python 与 PyQt5 构建的卫星反演水深（SDB）处理图形界面：读取 GeoTIFF 多波段影像与 ESRI Shapefile 深度样本，选择深度列与方向、设置深度限制窗口后，用 K 近邻、多元线性回归或随机森林三种回归方法拟合训练样本并生成水深预测，超参数可调用 scikit-learn 用户指南说明调整。v4 起核心处理逻辑拆分为独立的 sdb 包，可不通过 GUI 直接使用；提供 Windows 可执行文件与源码两种运行方式。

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

- GUI 化的卫星影像水深预测流程，无需编程技能
- 支持 KNN、多元线性回归、随机森林三种回归方法并可调超参数
- 核心处理拆分为独立 sdb 包，支持脱离 GUI 使用
- 提供 conda/pixi 多环境配置（core/GUI/notebook/打包）

## 适用场景

- 不用写代码，用卫星影像与实测深度样本生成水深图
- 以图形界面探索不同回归方法与参数对水深预测的影响
- 以 Python 库方式批量运行卫星水深反演流程

## 场景标签

 · 领域:遥感/海洋测绘

## 证据(README 行号)

> L9: Mainly, there are two types of methods to create a bathymetric prediction using satellite imagery. Two of which are 
> L11: There are not many GUI (Graphical User Interface) based software to predict bathymetric depth using satellite image
> L162: Next, select your desired regression method. There are three options to select, which are K-Nearest Neighbors, Mul

## 星数曲线

```mermaid
xychart-beta
    title "rifqiharrys/sdb_gui 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-26", "2027-01-01"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-12-02 52 → 2027-01-01 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `caf2233b1359` · [字段定义](../../DATASET.md)*
