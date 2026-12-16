# TNY-Robotics/TNY-360

⭐ 386 · C++ · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/TNY-Robotics/TNY-360) · [官网](https://tny-robotics.com/tny-360) · 组织维护

**开源四足机器人：硬件+固件+3D模型全套自建方案**

面向个人制作者的开源四足机器人项目，提供 3D 打印文件（STL/3MF）、PCB 设计与基于 ESP32-S3 的 ESP-IDF C++ 固件。采用双核架构：Core 0 处理 WebSocket 与 UI 编排，Core 1 运行 200Hz 运动学/控制闭环；通过经 Op-Amp 缓冲板改造的 MG996R 舵机实现位置反馈，支持机械限位自动标定与网页端错误诊断。可经积木式编程界面或 Python/JS/TS SDK 编程，背部扩展口支持自定义模块。许可为 CC BY-NC-SA 4.0（非商业）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全套自建材料：STL/3MF 打印文件、PCB 设计、ESP32-S3 固件
- 双核架构：200Hz 闭环控制与 WebSocket/UI 编排分离
- Op-Amp 缓冲板改造 MG996R 舵机实现位置反馈
- 积木编程界面与 Python / JS/TS SDK

## 适用场景

- 自己 3D 打印并组装一台四足机器人
- 学习 ESP-IDF 嵌入式控制与舵机闭环反馈
- 通过 SDK 或扩展口二次开发机器人功能

## 场景标签

 · 领域:机器人/硬件开发

## 证据(README 行号)

> L26: * 🧠 **ESP32-S3 Firmware** - The ESP-IDF C++ firmware & drivers powering the robot.
> L31: * 🧬 **Dual-Core Architecture:** A segregated system using the ESP32-S3. Core 0 ("Brain") handles WebSockets, UI, an

## 星数曲线

```mermaid
xychart-beta
    title "TNY-Robotics/TNY-360 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-22", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 361 --> 388
    line [363, 364, 365, 366, 374, 381, 383, 385, 386, 386]
```

2026-11-17 363 → 2026-12-16 386（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `ae8923af69f5` · [字段定义](../../DATASET.md)*
