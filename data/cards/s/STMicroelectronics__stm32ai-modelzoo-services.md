# STMicroelectronics/stm32ai-modelzoo-services

⭐ 181 · C · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/STMicroelectronics/stm32ai-modelzoo-services) · 组织维护

**面向 STM32 嵌入式开发者的边缘 AI 模型库与工作流服务**

ST 的 STM32 AI Model Zoo 服务仓库，提供覆盖计算机视觉、音频与传感任务的预训练参考模型和用例示例，支持用户使用自有数据做迁移学习与微调，并以 YAML 配置驱动的工作流串联训练、评估、预测、量化、基准测试与部署到 STM32 设备的全流程。附 ST Edge AI Model Explorer 网页界面用于浏览模型与基准，以及 Config Generator 图形界面通过 python run-ui.py 启动生成配置。面向嵌入式工程师与 AI 从业者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供面向 STM32 的预训练模型库，覆盖 18 种视觉/音频/传感用例
- YAML 配置驱动的训练、量化、基准测试与部署工作流，可单独运行或串联
- Config Generator 图形界面生成与校验配置，无需手写 YAML
- 支持使用自有数据集迁移学习与微调现有模型

## 适用场景

- 为 STM32 设备寻找并部署边缘 AI 参考模型
- 用自有数据微调图像分类或目标检测等模型并量化部署
- 通过图形界面生成模型训练与部署的配置文件

## 场景标签

`模型评测` `目标检测` `微调` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L3: **Welcome to the STM32 AI Model Zoo, part of ST's Model Factory. Whether you are an embedded engineer bringing intel
> L5: The STM32 AI Model Zoo supports a wide range of computer vision, audio, and sensing tasks. Start with a model from t

## 星数曲线

```mermaid
xychart-beta
    title "STMicroelectronics/stm32ai-modelzoo-services 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 170 --> 182
    line [171, 172, 174, 175, 177, 178, 179, 180, 181, 181]
```

2026-11-25 171 → 2026-12-24 181（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `25c58199843d` · [字段定义](../../DATASET.md)*
