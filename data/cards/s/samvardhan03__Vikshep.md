# samvardhan03/Vikshep

⭐ 25 · Python · AGPL-3.0 · 推送 2026-11-10 · [GitHub](https://github.com/samvardhan03/Vikshep) · [官网](https://vikshep.vercel.app/) · 个人维护

**面向物理科研的确定性小波散射特征提取管线**

Vikshep 是面向科学数据（高能物理 Geant4 输出、HDF5、The Well 等）的确定性特征提取平面：将事件栅格化为 2-D phi×theta 网格后计算固定解析 Morlet 小波散射级联（S0/S1/S2 与 r2 比值），供下游分类器、异常检测与校准回归使用；用加权 dCorr² DisCo 惩罚抑制质量雕刻。特征提取过程无参数学习，以 SHA3-256 OID 记录张量来源，跨平台位级一致。面向高能物理科研人员，CLI 以 PyPI 包分发，GPU 后端与桌面应用尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定解析 Morlet 小波散射级联（S0/S1/S2、r2），无参数学习
- DisCo 惩罚与精确加权 dCorr² 梯度的打标与校准管线
- SHA3-256 OID 溯源与 VDS-1 跨平台位一致一致性套件
- 多格式数据加载器：Geant4 CSV、ROOT、HDF5、The Well

## 适用场景

- 对 Geant4 模拟的喷射事件做无质量雕刻的打标
- 为物理数据的下游模型准备确定性散射特征
- 对 The Well 等大规模物理模拟数据做特征化与异常检测

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: Vikshep is a **deterministic feature-extraction plane** for scientific data — not a classifier,
> L22: trains calibration and DisCo-penalised tagging models on those features with the exact weighted
> L145: open core, compute S0/S1/S2 and r2 ratios, and train with the exact weighted dCorr² gradient.

## 星数曲线

```mermaid
xychart-beta
    title "samvardhan03/Vikshep 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e0f28d0969ff` · [字段定义](../../DATASET.md)*
