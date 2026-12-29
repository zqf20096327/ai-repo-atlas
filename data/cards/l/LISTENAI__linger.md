# LISTENAI/linger

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/LISTENAI/linger) · 组织维护 · 中文 README

**聆思 IOT 芯片的 PyTorch 8bit 量化训练工具**

基于 PyTorch 深度定制的量化训练工具，面向聆思 IOT 系列芯片：在前向过程中将激活和权重 Statistics量化到 8bit，通过参数调整得到量化无损模型。使用方式为在原始浮点训练代码中加入一行代码替换量化算子，沿用原有训练流程；量化算子符合 PyTorch 扩展规范即可自行添加。提供 pip、源码、docker 三种安装方式，附量化分布分析工具（生成离线 HTML 报告）、混合精度量化、TQT 训练及 ONNX 导出文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行代码替换量化算子，沿用原训练流程完成量化训练
- 可按 PyTorch 扩展算子规范添加自定义量化算子
- 量化分布分析工具生成可交互离线 HTML 报告
- 支持混合精度量化、TQT 训练与 ONNX 格式导出

## 适用场景

- 为聆思 IOT 芯片训练部署 8bit 量化模型
- 在既有 PyTorch 训练代码中加入量化而不改动流程
- 分析网络权重、偏置与激活的量化分布
- 将量化后的 PyTorch 模型导出为 ONNX 格式

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: linger基于PyTorch对聆思IOT系列芯片进行深度定制，在神经网络训练的前向过程中将激活和权重量化到8bit，通过参数调整得到量化无损的8bit模型
> L11: linger 是基于 PyTorch 的量化方案，在原始浮点训练代码中加入一行 linger 相关代码即可完成进行量化算子的替换，使用原始的训练流程即可完成量化训练，无需其他复杂设置

## 星数曲线

```mermaid
xychart-beta
    title "LISTENAI/linger 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-30 33 → 2026-12-29 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c4d0f914fb56` · [字段定义](../../DATASET.md)*
