# firefly-cpp/sport-activities-features

⭐ 22 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/firefly-cpp/sport-activities-features) · 组织维护

**Python 工具箱：从运动活动文件提取特征**

以 Python 包形式发布的运动活动文件特征提取工具箱，读取 TCX/GPX 文件及 Overpass API 节点，提取总距离、时长、卡路里等整体指标，识别山坡数量、平均海拔、爬坡距离与爬升比，解析区间（次数/时长/心率）并计算 Banister/Lucia TRIMP 训练负荷；集成 Visual Crossing 历史天气 API、Open-Elevation/OpenTopoData 高程数据，支持 TCX 转 GPX、地图可视化、死角识别，附带基准数据集、远程 API 与 GUI。MIT 许可，支持 Python 3.8–3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 TCX/GPX 文件并提取整体指标与地形特征（山坡数量、海拔、爬升比）
- 区间提取与 Banister/Lucia TRIMP 训练负荷计算
- 集成 Overpass API、Open-Elevation/OpenTopoData 与 Visual Crossing 天气数据
- 提供 pip/Alpine/Fedora/Arch 多种安装途径及远程 API 与 GUI

## 适用场景

- 从骑行/跑步的 TCX、GPX 记录批量提取地形与训练特征
- 给活动记录补充历史天气与高程数据
- 为运动数据挖掘研究准备特征数据集

## 场景标签

 · 领域:运动分析/数据挖掘

## 证据(README 行号)

> L1: sport-activities-features --- A minimalistic toolbox for extracting features from sports activity files written in P
> L42: For those seeking to venture further, we invite you to explore the realms of scientific papers on data mining that 
> L51: Prepare to be astounded by the capabilities of the sport-activities-features framework. It effortlessly handles TCX

## 星数曲线

```mermaid
xychart-beta
    title "firefly-cpp/sport-activities-features 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8149adf8aa4a` · [字段定义](../../DATASET.md)*
