# lierda-iot/CAT1.bis_OpenCPU

⭐ 10 · C · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/lierda-iot/CAT1.bis_OpenCPU) · [官网](https://opendocs.lierda.com) · 组织维护 · 中文 README

**Cat.1 模组 OpenCPU SDK：开发者直接在模组上开发应用**

利尔达面向 Cat.1 用户提供的 OPENSDK 开发系统，内核基于 FreeRTOS 的底包分离架构，提供任务/内存/异常管理、外设管理、休眠唤醒、安全启动与远程升级等功能。支持 NT26F6D0 全系列与 NT26K2 系列模组，按芯片和功能划分底包版本。开发环境支持 Windows 与 Linux（Ubuntu 20.04+，需 make、Python3 与 32 位运行库），用 Makefile 或 lierda_upgrade_tool 构建，产物经专用工具烧录。Apache License 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 FreeRTOS 的底包分离三层架构（底包/系统/用户层）
- 支持 NT26F6D0 全系列与 NT26K2 系列模组，按底包版本划分兼容型号
- 提供 UART/GPIO/I2C/SPI/USB/ADC/PWM 等外设资源管理
- 提供 app 空项目与 demo API 示例两套预设工程

## 适用场景

- 在 NT26 系列 Cat.1 模组上直接开发嵌入式应用
- 基于 demo 工程参考 API 用法后开发自定义业务代码
- 通过 OTA 远程升级维护部署在物联网设备上的固件

## 场景标签

 · 领域:嵌入式/IoT 开发工具

## 证据(README 行号)

> L7: OPENSDK is an open SDK development system developed by Lierda for Cat.1 users. The kernel is based on a base package
> L15: | [User Layer]   app        demo        ai        ...            |
> L42: |F6D_A|EC718PM D Series|812 KB|1 MB|780 KB|NT26F6D0 (all series) / NT26F7D0|

## 星数曲线

```mermaid
xychart-beta
    title "lierda-iot/CAT1.bis_OpenCPU 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `e1c2dde436b2` · [字段定义](../../DATASET.md)*
