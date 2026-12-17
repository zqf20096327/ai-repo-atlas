# STMicroelectronics/stm32ai-modelzoo-services

⭐ 178 · C · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/STMicroelectronics/stm32ai-modelzoo-services) · 组织维护

**面向嵌入式工程师的 STM32 边缘 AI 模型库与工作流服务**

ST Model Factory 旗下的 STM32 AI Model Zoo 服务仓库：提供覆盖计算机视觉、音频与传感任务的预训练模型与参考示例，支持从 ST Edge AI Model Explorer 选取模型或自带模型与数据集，经训练、评估、预测、量化、基准测试到部署到 STM32 设备的完整工作流。配置通过 YAML 示例、手写配置或图形化 Configurator 生成，各服务可单独运行或串联。README 未给出具体安装命令，文档入口指向专门的文档门户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 18 类应用用例（目标检测、图像分类、姿态估计、音频事件检测、时序回归等）
- 训练→评估→预测→量化→基准测试→部署的端到端工作流
- YAML 配置示例、手写配置与图形化 Configurator 三种配置途径
- ST Edge AI Model Explorer 提供预训练模型与基准的 web 检索界面

## 适用场景

- 为 STM32 设备挑选预训练模型作为项目起点
- 用自己的数据集做迁移学习或微调后部署到边缘设备
- 对模型在 STM32 上做量化与基准测试
- 通过图形界面配置并启动实验、跟踪日志与指标

## 场景标签

`模型评测` `目标检测` `微调` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L3: **Welcome to the STM32 AI Model Zoo, part of ST's Model Factory. Whether you are an embedded engineer bringing intel
> L5: The STM32 AI Model Zoo supports a wide range of computer vision, audio, and sensing tasks. Start with a model from t
> L7: Ready-to-use workflows take you from training and evaluation through prediction, quantization, and benchmarking to d

## 星数曲线

```mermaid
xychart-beta
    title "STMicroelectronics/stm32ai-modelzoo-services 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 169 --> 179
    line [170, 171, 172, 174, 175, 177, 178, 178]
```

2026-11-18 170 → 2026-12-17 178（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `41f99fbace19` · [字段定义](../../DATASET.md)*
