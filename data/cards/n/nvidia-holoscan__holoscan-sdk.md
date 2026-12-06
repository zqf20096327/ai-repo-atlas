# nvidia-holoscan/holoscan-sdk

⭐ 248 · C++ · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/nvidia-holoscan/holoscan-sdk) · [官网](https://nvidia-holoscan.github.io/) · 组织维护

**面向开发者构建低延迟流式传感器处理管线的 C++/Python SDK**

NVIDIA Holoscan SDK 提供 C++ 与 Python API，用于构建多速率传感器处理管线：应用通过类型化端口组合算子、声明时序要求，并将计算图编译为可检查的执行计划后运行。核心模块包含推理、视觉与可视化算子。安装途径包括 NGC 容器、Debian 包与 Python wheel，也可从源码构建；运行测试套件需经 NVIDIA Container Toolkit 访问 GPU。该 SDK 是 Holoscan 平台的一部分，与 HoloHub 社区组件、GPU 平台及开发者工具配套。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/Python 双 API，算子经类型化端口组合并编译为可检查执行计划
- 核心模块提供推理、视觉与可视化算子
- 提供 NGC 容器、Debian 包、Python wheel 三种安装途径
- 发布 agent 可读技能，供 AI 编码助手安装和使用 SDK

## 适用场景

- 为医疗设备等嵌入式传感器场景构建低延迟处理管线
- 在 GPU/Jetson 平台上组合推理与视觉算子
- 从 HoloHub 查找社区可复用组件

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: The **Holoscan SDK 5** provides C++ and Python APIs for multi-rate sensor-processing
> L6: running it. Core modules provide inference, vision, and visualization operators.

## 星数曲线

```mermaid
xychart-beta
    title "nvidia-holoscan/holoscan-sdk 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-22", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 230 --> 249
    line [231, 242, 244, 245, 247, 246, 247, 248, 248]
```

2026-11-06 231 → 2026-12-06 248（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ea0b29eca22d` · [字段定义](../../DATASET.md)*
