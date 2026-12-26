# roboflow/roboflow-python

⭐ 647 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/roboflow/roboflow-python) · [官网](https://docs.roboflow.com/python) · 组织维护

**Roboflow 官方 Python SDK：管理视觉数据集、训练与部署**

Roboflow 平台的官方 Python 包，用于以代码方式与托管在 Roboflow 上的模型、数据集和项目交互：创建与管理项目、上传图像/标注/数据集、发起模型训练、对托管模型或经 Roboflow Inference 自托管的模型运行推理。提供 CLI 子集、工作区/项目/版本三层对象模型，支持美国与欧盟数据驻留区域的认证。需要 Python 3.10+，完整安装约 400MB，另提供约 50MB 的轻量包用于嵌入式、CI 与 serverless 场景。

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

- 项目/数据集/标注上传与托管训练一站式管理
- 对托管模型及 Roboflow Inference 自托管模型运行推理
- 支持 US 与 EU 数据驻留平台及 API key/登录认证
- 提供 CLI 与 roboflow-slim 轻量安装（约 50MB）

## 适用场景

- 用 Python 脚本管理 Roboflow 上的数据集版本与增强配置
- 在代码中调用托管视觉模型做推理
- 通过 CLI 搜索图像并导出为 COCO 等格式数据集
- 在 CI 或 serverless 环境用轻量包管理工作区

## 场景标签

`模型训练` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L17: Roboflow provides everything you need to build and deploy computer vision models. `roboflow-python` is the official
> L23: 3. Start training vision models on Roboflow;
> L24: 4. Run inference on models hosted on Roboflow, or Roboflow models self-hosted via Roboflow Inference, and more.

## 星数曲线

```mermaid
xychart-beta
    title "roboflow/roboflow-python 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 640 --> 648
    line [641, 642, 643, 644, 645, 646, 647, 647]
```

2026-11-27 641 → 2026-12-26 647（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2a7e798e18e7` · [字段定义](../../DATASET.md)*
