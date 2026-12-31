# roboflow/roboflow-python

⭐ 647 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/roboflow/roboflow-python) · [官网](https://docs.roboflow.com/python) · 组织维护

**Roboflow 官方 Python SDK：管理视觉数据集、模型与部署**

Roboflow 官方 Python 包，用于与托管在 Roboflow 平台上的模型、数据集与项目交互：创建和管理项目、上传图像/标注/数据集、在 Roboflow 上启动训练、运行云端流式作业并读取实时预测、对托管或自托管（Roboflow Inference）的模型执行推理。支持 CLI 操作与 API key 认证，支持 EU 数据驻留区域。需 Python 3.10+，完整安装约 400MB，另提供约 50MB 的轻量版 roboflow-slim（不含推理/训练）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据集/标注/项目管理与多格式数据集导出（如 COCO）
- 云端训练启动与自托管 Roboflow Inference 模型推理
- CLI 命令行工具支持搜索导出等免写代码操作
- 轻量包 roboflow-slim 将安装体积从 ~400MB 降至 ~50MB

## 适用场景

- 在 Python 中管理 Roboflow 工作区的数据集与项目
- 训练视觉模型并调用托管或自托管模型做推理
- 在 CI 或嵌入式设备上用轻量包管理工作区

## 场景标签

 · 领域:计算机视觉/开发工具

## 证据(README 行号)

> L17: Roboflow provides everything you need to build and deploy computer vision models. `roboflow-python` is the official
> L25: 5. Run inference on models hosted on Roboflow, or Roboflow models self-hosted via Roboflow Inference, and more.

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/roboflow-python 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-31"]
    y-axis "stars" 640 --> 648
    line [641, 642, 643, 644, 645, 646, 647, 647]
```

2026-12-01 641 → 2026-12-31 647（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `50ce534ff290` · [字段定义](../../DATASET.md)*
