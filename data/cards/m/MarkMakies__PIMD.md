# MarkMakies/PIMD

⭐ 10 · Python · GPL-3.0 · 推送 2026-09-14 · [GitHub](https://github.com/MarkMakies/PIMD) · 个人维护

**自制多频带脉冲感应金属探测器：固件、PC 工具与硬件全开源**

从零设计的脉冲感应（PI）金属探测器项目，包含 RP2040 固件、三个 PyQt6 桌面工具（实时监测 GUI、Mode 2 热图与 ML 数据桥、延迟校准工具）与 KiCad 硬件设计。核心机制是循环扫描用户定义的工作点网格，每帧输出二维衰减空间矩阵（频率/脉宽 × 衰减幅度），用于区分铁磁/非铁磁/交叉三类目标并支持多目标线性分解。探测器作为 RTK-GPS 自主地面机器人 Roverling 的载荷运行，检测事件带厘米级位置标签并经 LoRa 回传。PC 工具与固件均无需编译，通过 pip 安装依赖后即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多频带衰减空间矩阵，每帧输出供分类器使用的二维数据
- 17 目标标注语料验证：签名形状随距离不变且跨会话可重复
- 三类目标区分（铁磁/非铁磁/交叉）且重叠目标线性分解（0.99 相关）
- RTK-GPS 位置打标与 LoRa 遥测，面向自主勘测

## 适用场景

- 拖拽式自主地面勘测并给每个检测点打 GPS 标签
- 采集目标签名语料训练分类模型
- 在桌面 GUI 上实时查看单工作点遥测与衰减热图
- 校准采样延迟并导出标定后的工作剖面

## 场景标签

 · 领域:嵌入式/开源硬件与地球物理勘测

## 证据(README 行号)

> L28: two-dimensional **decay-space matrix** — frequency/pulse-width on one axis, decay-amplitude (time) on
> L44: - A multi-band decay-space matrix recovering **multi-time-constant discrimination from a PI platform** — something 
> L50: - Three PyQt6 desktop tools: live Mode 1 GUI, the Mode 2 heatmap + ML-data bridge (`ClassViz`, including a self-des

## 星数曲线

```mermaid
xychart-beta
    title "MarkMakies/PIMD 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1069960a7fef` · [字段定义](../../DATASET.md)*
