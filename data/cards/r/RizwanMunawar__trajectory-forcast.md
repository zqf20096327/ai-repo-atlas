# RizwanMunawar/trajectory-forcast

⭐ 28 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/RizwanMunawar/trajectory-forcast) · [官网](https://rizwanai.com) · 个人维护

**实时视频目标跟踪与轨迹预测：YOLO+卡尔曼滤波**

轻量级 Python 包，基于 Ultralytics YOLO 检测，结合 ByteTrack 跟踪与置信度感知的卡尔曼滤波，从视频或流中跟踪目标并预测其未来位置。管道为 YOLO 检测→目标跟踪→运动历史→卡尔曼预测→未来轨迹；测量噪声随检测置信度自适应缩放，支持浮点 32 状态数组与每帧一次批量 CPU 传输，并提供 --profile 逐帧计时与可复现合成微基准脚本。依赖 Python 3.9+ 与 Ultralytics 8.4.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YOLO 检测→跟踪→卡尔曼滤波→未来轨迹的完整管道
- 测量噪声随检测置信度自适应缩放（confidence_floor/exponent）
- CLI 与 Python 双入口，YAML 配置预测步数、历史长度等参数
- --profile 逐帧计时与可复现合成微基准脚本

## 适用场景

- 车辆轨迹预测与交通分析
- 行人运动预测
- 机器人与自主系统感知
- 视频监控与运动分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L12: Trajectory Forecast is a lightweight Python package for real-time **object tracking and trajectory forecasting with
> L107: `YOLO detection → Object tracking → Motion history → Kalman forecasting → Future trajectory`

## 星数曲线

```mermaid
xychart-beta
    title "RizwanMunawar/trajectory-forcast 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-03 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `546a2499a78b` · [字段定义](../../DATASET.md)*
