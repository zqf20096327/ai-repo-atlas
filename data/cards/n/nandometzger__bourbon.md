# nandometzger/bourbon

⭐ 13 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/nandometzger/bourbon) · 个人维护

**从 Sentinel-2 影像生成人口密度地图的轻量蒸馏模型**

Bourbon 是 POPCORN（Bag-Of-Popcorn）模型的轻量蒸馏版本，仅用 Sentinel-2 影像估算人口，输出人口密度地图。学生模型为单流 ResNet，活跃参数约 19k，蒸馏训练约 40 epochs。提供 bourbon-predict 一条命令的端到端推理（自动抓取影像并预测）与 bourbon-timeseries 时序人口追踪（生成 GIF、趋势曲线、CSV）。v1.2 增加基于时间增广集成的空间不确定性量化，以及按云量加权的掩膜集成策略。影像源支持 Microsoft Planetary Computer（免 API key）和 Google Earth Engine（需另装 earthengine-api 并认证）。在 Rwanda 基准上报告 R² 70、MAE 8.3、RMSE 18.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅依赖 Sentinel-2 的单流 ResNet 学生模型（约 19k 活跃参数）
- bourbon-predict 一条命令完成影像抓取与人口地图推理
- 时序 nowcasting 输出增长 GIF、趋势图与 CSV
- 云量加权掩膜集成与空间不确定性量化

## 适用场景

- 给定目标坐标与日期生成人口分布地图
- 追踪某城市多年人口增长并导出时序动画
- 多云热带地区生成无缺口的人口制图

## 场景标签

 · 领域:遥感/地理空间分析

## 证据(README 行号)

> L3: **Bourbon** is a lightweight, distilled version of the POPCORN model for population estimation from Sentinel-2 satel
> L27:  * **Architecture**: A compact, single-stream **ResNet** backbone that relies purely on **Sentinel-2** (no dependen

## 星数曲线

```mermaid
xychart-beta
    title "nandometzger/bourbon 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-10 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a56799bbde67` · [字段定义](../../DATASET.md)*
