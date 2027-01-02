# Nongfsq/ftop

⭐ 474 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Nongfsq/ftop) · [官网](https://github.com/Nongfsq/ftop/releases/latest) · 个人维护 · 中文 README

**Apple Silicon Mac 上的悬浮玻璃面板系统监视器**

面向 Apple Silicon Mac 的原生窗口系统监视器，以一个可任意缩放的悬浮面板取代常驻终端标签页：显示每核使用率与频率、内存/压缩/swap、网络上下行、GPU 使用与显存功耗、整机功耗、温度，以及折叠辅助进程后的应用排行，仅显示当前状态、无历史曲线。支持菜单栏显示 1-3 项读数、JSON5 配置文件、隐藏时停止采集以降低占用、每日自更新与 sudo ftop grant 查看系统进程。限制：仅 Apple Silicon、需 macOS 15+，频率/温度依赖私有接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面板任意缩放时自动适配布局，内容不裁剪不留空
- 每核一列显示使用率与实时频率，GPU 独立列并显示显存与瓦数
- 隐藏或完全遮挡时停止读取，占用降至 0.0–0.1%
- 菜单栏可并排显示最多三项读数（CPU/内存/swap/GPU/网络/功耗）

## 适用场景

- 本地模型运行、agent 编译或长时间构建时一眼查看核、内存、网络占用
- 定位哪个应用占用 CPU/GPU 资源
- 常驻菜单栏查看系统状态而不开窗口

## 场景标签

 · 领域:系统工具/桌面应用

## 证据(README 行号)

> L13: ftop replaces the terminal monitor you keep open in a spare tab with a native window
> L40: |**GPU**|A column of its own beside the cores. The fill is usage weighted by clock, unlike the cores' busy time, so

## 星数曲线

```mermaid
xychart-beta
    title "Nongfsq/ftop 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 454 --> 474
    line [455, 457, 458, 461, 460, 461, 462, 463, 464, 465, 464, 467, 469, 468, 469, 472, 473, 473]
```

2026-12-03 455 → 2027-01-02 473（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5afcdb37f167` · [字段定义](../../DATASET.md)*
