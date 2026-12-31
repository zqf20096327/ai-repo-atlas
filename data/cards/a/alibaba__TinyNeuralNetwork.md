# alibaba/TinyNeuralNetwork

⭐ 885 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/alibaba/TinyNeuralNetwork) · 组织维护 · 中文 README

**面向开发者的 PyTorch 模型压缩与转换框架**

基于 PyTorch 的深度学习模型压缩框架，功能覆盖神经网络架构搜索、剪枝、量化与模型转换。通过 Graph Tracer 自动捕获算子连接关系以自动化剪枝与量化流程，Graph Modifier 自动处理算子修改带来的子图依赖失配；量化以 PyTorch QAT 为后端并自动化算子融合，支持模拟 bfloat16 训练；可将浮点与量化后的 PyTorch 模型转换为 TFLite 用于端侧部署。README 注明已用于天猫精灵、海尔电视、优酷等设备部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Graph Tracer 自动捕获计算图以自动化剪枝与量化
- 实现 OneShot、ADMM、NetAdapt、Gradual 等多种剪枝算法
- 以 PyTorch QAT 为后端的量化感知训练，支持模拟 bfloat16
- 浮点与量化 PyTorch 模型转 TFLite 的转换器

## 适用场景

- 对 PyTorch 模型做剪枝或量化以压缩模型体积
- 将 PyTorch 模型转换为 TFLite 做端侧部署
- 为 IoT 设备部署轻量化模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4: TinyNeuralNetwork is an efficient and easy-to-use deep learning model compression framework, which contains features
> L27: + Computational graph capture: The Graph Tracer in TinyNeuralNetwork captures connectivity of PyTorch operators, wh

## 星数曲线

```mermaid
xychart-beta
    title "alibaba/TinyNeuralNetwork 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-31"]
    y-axis "stars" 881 --> 886
    line [882, 883, 884, 883, 884, 885, 885]
```

2026-12-01 882 → 2026-12-31 885（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2e2f953c1bc9` · [字段定义](../../DATASET.md)*
