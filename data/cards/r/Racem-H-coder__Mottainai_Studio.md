# Racem-H-coder/Mottainai_Studio

⭐ 3 · HTML · MIT · 推送 2026-11-22 · [GitHub](https://github.com/Racem-H-coder/Mottainai_Studio) · 组织维护

**面向突尼斯农场的灌溉抽水错峰调度器：用水箱移动抽水时间**

基于水箱（jabia）缓冲的灌溉调度系统：将抽水时间与灌溉时间解耦，在电网短缺窗口外抽水入箱，灌溉照常进行。核心管线三步：LightGBM 预测馈线负载（p50/p90）、HiGHS 线性规划按 48 个半小时槽安排各泵运行、CUSUM 异常检测器核验水量与电耗平衡。硬件端用 ESP32 控制箱内置本地安全规则（浮球开关、储备水位、断链自治），服务器每小时重规划。全部结果基于合成 Cap Bon 区仿真（200 农场、730 天、15 分钟分辨率），非实测。KIZUNA 2026 黑客松十强项目。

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

- LightGBM 日前负载预测（p50/p90 校准带，p90 覆盖率 89.4%）
- HiGHS 线性规划每小时重排抽水计划，配 p90 裕度约束馈线容量
- 水箱端离线安全规则：浮球停泵、储备水位、60 秒无指令自治
- 异常检测器（精度 81%、召回 64%，仿真）捕获泄漏/干转/泵故障

## 适用场景

- 在轮换限电地区保持农田灌溉不中断
- 按分时电价把抽水移出高峰时段以降低电费
- 通过水量-电耗平衡核验发现慢渗漏与泵故障

## 场景标签

 · 领域:农业/能源管理（智慧灌溉）

## 证据(README 行号)

> L40: **The AI pipeline in three steps.** (1) A forecaster predicts the village's electricity load, (2) an
> L75: **The forecaster.** A LightGBM model forecasts the feeder's non-pump load (homes, AC, services) day-ahead at
> L56:     W["Weather<br/>(Open-Meteo + temperature forecast)"] --> F["Forecaster<br/>LightGBM, p50 + p90 base load<br/>is

## 星数曲线

```mermaid
xychart-beta
    title "Racem-H-coder/Mottainai_Studio 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `691199f63aeb` · [字段定义](../../DATASET.md)*
