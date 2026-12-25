# OpenIteration/PerfLimiter

⭐ 5 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/OpenIteration/PerfLimiter) · [官网](https://openiteration.github.io/PerfLimiter/) · 个人维护

**给 Apple Silicon Mac 用户的菜单栏 CPU/GPU 性能限制与监控工具**

开源的 macOS 菜单栏应用：通过 GPU 驱动固件电源目标限制 GPU 功率（实验性），以 CPU 时间预算近似限制 CPU 用量，并提供风扇转速控制、Low Power Mode 切换、电池健康、7 天本地历史与整机监控（CPU/GPU/Neural Engine 用电、温度、时钟）。README 声明仅在 MacBook Pro M4 Max 上实测，GPU 功率目标依赖未公开的驱动属性，不支持 Intel Mac。安装需管理员账号安装一次 helper，提供 dmg 下载与源码构建两种方式，附带 plctl 命令行客户端。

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

- GPU 功率目标通过驱动固件属性设置（0-100%，实验性）
- CPU 限制以 100ms 片内的 SIGSTOP/SIGCONT 时间预算实现
- 监控 CPU/GPU/NPU 用电、温度、内存、风扇、电池与最繁忙应用
- 附带 plctl 命令行客户端与崩溃后自动回退的保护机制

## 适用场景

- 长时间本地推理或渲染时压低 GPU 功耗换能效
- 限制后台应用的 CPU 占用
- 监控电池健康并接收 70% 充电提醒
- 自定义风扇转速策略

## 场景标签

 · 领域:系统工具/硬件监控

## 证据(README 行号)

> L1: PerfLimiter: Your Mac. Your Performance. Your Control. Menu-bar CPU and GPU limiter for Apple Silicon
> L3:  A free, open-source menu-bar app that limits GPU power (experimental), limits CPU usage approximately
> L81: - A Mac with Apple Silicon (M1 or later). Intel Macs are not supported.

## 星数曲线

```mermaid
xychart-beta
    title "OpenIteration/PerfLimiter 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-21 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `48155cc5ac30` · [字段定义](../../DATASET.md)*
