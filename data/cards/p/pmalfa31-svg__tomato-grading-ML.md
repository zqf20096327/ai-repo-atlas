# pmalfa31-svg/tomato-grading-ML

⭐ 18 · C · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pmalfa31-svg/tomato-grading-ML) · 个人维护

**用多光谱线扫描读数做番茄成熟度五级分级的研究与嵌入式实现**

基于分选机线扫描传感器（RGB+三个近红外波段）读数的研究项目：153 个番茄、五级成熟度标度，比较红绿归一化指数阈值规则与 LDA、随机森林、有序回归、小型神经网络等模型，使用 5 折分层交叉验证、bootstrap 置信区间与跨日迁移测试；核心发现是四阈值红绿指数规则与其他模型在统计不确定度内相当。规则被实现为 C 微控制器程序（在模拟 ESP32 上测试）、PLC 功能块与操作员界面。附短论文 paper/paper.pdf。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 红绿通道归一化指数 + 四阈值规则，80% 分级准确率（95% CI 73–86%）
- 与随机森林、LDA、有序回归、神经网络等模型交叉验证对比
- C 微控制器实现（模拟 ESP32 测试）、PLC 功能块与操作员界面
- 分析传感器暗电平、光照减弱等变化的模型稳健性

## 适用场景

- 分选线上用单传感器读数估计番茄成熟度等级
- 在微控制器或 PLC 上部署简单的分级规则
- 评估更复杂模型在嵌入式分选场景下是否值得采用

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: Sorting machines grade tomatoes by colour while the fruit moves on a belt. This project asks how much of a five-grad
> L20: The rule is also implemented as a sorting system: a C program for microcontrollers, tested on an emulated ESP32, an
> L13: 1. **One index performs as well as larger models.** The normalised difference between the red and green channels, w

## 星数曲线

```mermaid
xychart-beta
    title "pmalfa31-svg/tomato-grading-ML 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aeb50a1a0fe1` · [字段定义](../../DATASET.md)*
