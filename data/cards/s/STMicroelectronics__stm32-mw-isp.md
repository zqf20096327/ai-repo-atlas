# STMicroelectronics/stm32-mw-isp

⭐ 10 · C · NOASSERTION · 推送 2026-09-15 · [GitHub](https://github.com/STMicroelectronics/stm32-mw-isp) · 组织维护

**面向 STM32 相机应用的 ISP 中间件库，含 2A 算法**

运行在 STM32 目标板上的图像信号处理中间件库，承载自动曝光（AE）与自动白平衡（AWB）等 2A 算法，提供控制 ISP 管线（DCMIPP）与加载传感器调优文件的机制。通过编译标志 ISP_MW_TUNING_TOOL_SUPPORT 可启用与 STM32 ISP IQTune 桌面应用的 USB 通信以进行调优。库由 isp 核心与 isp_param_conf 传感器调参集合组成，支持 5MP 以上相机（VD65G4、VD66GY、IMX477 等），依赖 HAL 1.4.0，并提供 Preview 示例应用。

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

- 提供自动曝光与自动白平衡（2A）算法，带收敛速度参数
- 支持加载传感器 ISP 调优文件（isp_param_conf 集合）
- 通过 USB 与 STM32 ISP IQTune 桌面应用通信进行调优
- 支持 VD65G4、VD66GY、VD1943、IMX477 等相机，含双缓冲防撕裂

## 适用场景

- 在 STM32 微控制器上开发嵌入式相机应用
- 配合 STM32 ISP IQTune 工具对 ISP 参数进行调优
- 接入 5MP 以上相机传感器并配置调参文件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: The ISP Library middleware (running on the target) hosts 2A algorithms
> L6: (Auto Exposure and Auto White Balance) and mechanisms to control the
> L7: ISP and load sensor ISP tuning file.

## 星数曲线

```mermaid
xychart-beta
    title "STMicroelectronics/stm32-mw-isp 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2f26416ffefb` · [字段定义](../../DATASET.md)*
