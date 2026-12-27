# rtrelease/Jetson-Symbolics-Neuromorphics

⭐ 16 · 推送 2026-12-26 · [GitHub](https://github.com/rtrelease/Jetson-Symbolics-Neuromorphics) · 个人维护

**Jetson 边缘实验室的符号 AI 与神经形态建模实验笔记集**

面向使用 Nvidia Jetson、DGX Spark 与 GPU 系统的边缘研究实验室，提供一系列 AI 实验笔记与软件构建指引：将 CLIPS 符号编程（含 GraalVM/grCUDA 加速）接入深度神经网络开发环境，覆盖神经形态建模、本体集成、微控制器电路建模、医学影像（MONAI）与本地 LLM 运行等内容。形式为编号条目的实验记录集合，附截图与开源软件链接，无统一安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLIPS 符号 AI 编程的 Jetson/AGX Orin 构建与 GraalVM 二进制更新
- Ollama 在 AGX Orin 上运行开源权重 LLM 并用于计算解剖任务
- MONAI 影像、ACT-R、Nengo、Owlready2 等工具的集成笔记
- Arduino/Circuit Python 微控制器与模拟神经形态硬件控制

## 适用场景

- 在 Jetson 边缘设备上搭建神经符号 AI 实验环境
- 为高中 AI/CV 与机器人教学配置低成本实验工作站
- 结合本体与深度网络做脑部 MRI 神经解剖结构识别实验
- 在边缘设备本地运行开源 LLM 并做能力对比

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9:  1. Adding symbolic AI programming to Jetson deep neural network development systems
> L26:  18. **Updates 2025** - Latest Jetson CLIPS binaries - - - GraalVM for Linux aarch64
> L45:  37. **Ollama Server** runs most available open weights LLMs on AGX Orin - Comparing models' operational capabiliti

## 星数曲线

```mermaid
xychart-beta
    title "rtrelease/Jetson-Symbolics-Neuromorphics 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-28 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a64d6ca58748` · [字段定义](../../DATASET.md)*
