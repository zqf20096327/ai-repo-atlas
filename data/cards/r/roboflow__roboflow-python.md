# roboflow/roboflow-python

⭐ 642 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/roboflow/roboflow-python) · [官网](https://docs.roboflow.com/python) · 组织维护

**Roboflow 官方 Python SDK：管理视觉数据集、模型与部署**

Roboflow 平台的官方 Python 客户端包，用于管理托管在 Roboflow 上的项目、数据集与模型：可创建项目、上传图像与标注、生成带预处理和增强配置的数据集版本、触发云端训练、以多种格式下载数据集版本，以及对 Roboflow 托管模型或经 Roboflow Inference 自托管的模型运行推理。需 Python 3.10+，使用前须以 Roboflow 账号登录或配置 API key，支持 EU 数据驻留区域；另提供 CLI 命令行工具，并支持轻量安装（roboflow-slim，约 50MB）以跳过 OpenCV 等重型依赖。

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

- 管理 Workspace/Project/Version 三级对象：上传数据、生成数据集版本、启动训练与部署
- 对 Roboflow 托管模型或自托管 Roboflow Inference 模型运行推理
- 支持搜索图像并导出为 COCO 等格式的数据集（CLI 或 Python）
- 支持 Roboflow EU 数据驻留区域与轻量安装 roboflow-slim

## 适用场景

- 用 Python 脚本批量上传图像与标注到 Roboflow 项目
- 触发云端训练并导出适配不同模型格式的数据集版本
- 调用托管或自托管模型对图像运行推理
- 在 CI 或嵌入式环境中用轻量包做工作区管理与视觉事件处理

## 场景标签

 · 领域:计算机视觉/模型管理平台客户端

## 证据(README 行号)

> L17: Roboflow provides everything you need to build and deploy computer vision models. `roboflow-python` is the official
> L21: 1. Create and manage projects;
> L24: 4. Run inference on models hosted on Roboflow, or Roboflow models self-hosted via Roboflow Inference, and more.

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/roboflow-python 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-11-20", "2026-12-03", "2026-12-05"]
    y-axis "stars" 635 --> 643
    line [638, 636, 641, 642, 641, 642, 641, 642, 642]
```

2026-11-02 638 → 2026-12-05 642（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `664bd1182f34` · [字段定义](../../DATASET.md)*
