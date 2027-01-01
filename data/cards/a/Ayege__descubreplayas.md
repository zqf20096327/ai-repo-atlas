# Ayege/descubreplayas

⭐ 13 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Ayege/descubreplayas) · [官网](https://descubreplayas.com.do/) · 个人维护

**面向多米尼加海岸的马尾藻卫星监测与漂移预警系统**

POC 级预警系统：从 Sentinel-2 影像检测漂浮马尾藻，用 NOAA/USF 每日 AFAI 校验与补洞，通过 Copernicus 洋流与 Open-Meteo 风场以粒子系综做 0–72 小时漂移推演，对多米尼加 14 个海岸带与 55 处海滩输出到达概率、风险等级与 ETA。7/14/21 天展望在梯度提升、持续性与季节气候学之间按 walk-forward 技能分数择优发布；游客报告作为评分真值。含 Streamlit 海滩地图、FastAPI、Telegram 告警与访客上报，流水线经 GitHub Actions 每 6 小时运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Sentinel-2 FAI 检测 + NOAA/USF AFAI 校验与云天补洞
- 粒子系综沿真实 Copernicus 洋流与 Open-Meteo 风场漂移
- ML/持续性/季节气候学按技能分数择优的预测发布门控
- 游客海滩报告作为预测评分的 ground truth，Telegram 告警订阅

## 适用场景

- 查看多米尼加 55 处海滩的马尾藻到达风险与 ETA
- 订阅 Telegram 接收所在海岸带的高风险告警
- 以游客身份上报海滩实况，参与预测评分

## 场景标签

 · 领域:地球观测/环境监测

## 证据(README 行号)

> L5: Detects floating sargassum from satellite imagery (Sentinel-2, checked and gap-filled with NOAA/USF daily AFAI), dri
> L125: |6|`model.py`|7 / 14 / 21 d|Best walk-forward scorer of calibrated gradient boosting, persistence and seasonal|

## 星数曲线

```mermaid
xychart-beta
    title "Ayege/descubreplayas 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `088db6ce4172` · [字段定义](../../DATASET.md)*
