# l1ve709/NeuroPace-RDNA

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/l1ve709/NeuroPace-RDNA) · 个人维护

**AMD RDNA 显卡的 DPC 延迟采集与进程调度调整工具**

面向 AMD Radeon Windows 系统的遥测与调度工具集：C++ 采集器读取 ETW DPC/ISR 时长与 ADLX 指标，Python 端运行 28 特征 ONNX 分类器并通过命名管道输出，附带本地 Node/Vue 仪表盘展示遥测、日志与模块控制；实验性的进程亲和性与线程优先级调整带定时回滚。模型用合成数据训练，官方声明预测准确性与游戏性能改进未经可复现录像验证；GPU 功耗控制功能已禁用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ETW DPC/ISR 时长与 AMD ADLX 指标采集（ADLX 可选）
- 28 特征 ONNX 分类器推理，命名管道输出
- 进程亲和性与线程优先级调整（实验性，带定时回滚）
- 本地 Node/Vue 仪表盘与 frametime CSV 离线分析

## 适用场景

- 排查 AMD 显卡系统上的 DPC 延迟尖峰
- 本地仪表盘查看 GPU 遥测与模块运行状态
- 对实测 frametime CSV 做离线卡顿分析

## 场景标签

 · 领域:系统工具/性能监控

## 证据(README 行号)

> L5: NeuroPace collects ETW DPC/ISR durations and AMD ADLX metrics, runs a 28-feature ONNX classifier, and exposes a loca
> L11: - Experimental process affinity and thread priority adjustments with timed rollback.
> L15: GPU power control is currently unavailable. The former implementation passed watts to an ADLX API that expects perc

## 星数曲线

```mermaid
xychart-beta
    title "l1ve709/NeuroPace-RDNA 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `36b234ba3bea` · [字段定义](../../DATASET.md)*
