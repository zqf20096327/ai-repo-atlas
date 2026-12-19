# coledd/nn

⭐ 38 · C · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/coledd/nn) · 组织维护

**面向单片机与嵌入式系统的轻量神经网络 C 库**

以 C 语言实现的轻量神经网络库，核心 `nn.[ch]` 可直接并入嵌入式工程，无需携带仓库其他文件。仓库另含模型工具（剪枝、8-bit 量化/反量化、格式导入导出、模型摘要）与八个自包含示例：手写数字识别、手势识别、跌倒检测、唤醒词检测、图像分类、血细胞目标检测、工业预测性维护等，每个示例带独立 Makefile 与以技术论文形式撰写的说明文档。桌面端训练，库与特征提取代码可部署到固件端运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心 nn.[ch] 可独立拉入嵌入式项目，仅依赖 <math.h> 等
- 提供剪枝与 8-bit 量化工具减小模型体积
- 支持 RNN/GRU/LSTM/CNN/全连接等多种架构
- 八个端到端示例覆盖图像、音频、IMU 时序等输入类型

## 适用场景

- 在单片机上运行图像分类或唤醒词检测模型
- 对加速度计时序流做手势或跌倒事件检测
- 工业设备振动数据的故障模式识别与预测性维护

## 场景标签

`推理引擎` `模型量化` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: This is a lightweight neural network library for use in microcontrollers and embedded systems.
> L15: 1. `nn.[ch]` - The neural net library, which can be pulled directly into your embedded project. Nothing else in thi
> L39: 12. `examples/character_recognition/` - Recognizes handwritten digits (MNIST), with two training programs sharing t

## 星数曲线

```mermaid
xychart-beta
    title "coledd/nn 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-20 38 → 2026-12-19 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2d97cc0a5381` · [字段定义](../../DATASET.md)*
