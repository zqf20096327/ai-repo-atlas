# aicell-lab/bioengine

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aicell-lab/bioengine) · [官网](https://bioimage.io/#/bioengine) · 组织维护

**生物图像 AI 的可扩展执行与适配平台**

BioEngine 是连接精选生物图像 AI 模型与可扩展算力的执行层：将 BioImage Model Zoo 的模型筛查、浏览器端微调、显微镜实时推理与应用部署封装为可通过 SKILL.md 契约被通用 AI agent 调用的 GPU 服务。提供公共实例（Web dashboard）、Python SDK、CLI 与 worker 部署模式（单机、SLURM/HPC、Kubernetes/KubeRay）。面向生物学家与设施管理员；后者可在自有硬件上部署私有 worker。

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

- SKILL.md 纯文本契约，任何 agent 读取即可调用 GPU 服务
- 模型筛查：查询 BioImage Model Zoo、跨候选推理并按 mAP 排序
- 浏览器端协同微调，模型可发布回 Model Zoo
- 支持单机、SLURM/HPC（Apptainer）、Kubernetes（KubeRay）三种部署模式

## 适用场景

- 生物学家通过 AI agent 筛查并运行生物图像分割模型
- 显微成像的闭环实时推理
- 在机构 HPC 集群上部署私有推理 worker
- 用自然语言让 agent 生成并部署分析应用

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5:  **The execution and adaptation layer between curated bioimage AI and scalable compute**
> L48: BioEngine exposes all capabilities through a **SKILL.md contract** — a plain-text file designed for general-purpose

## 星数曲线

```mermaid
xychart-beta
    title "aicell-lab/bioengine 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-27", "2026-12-31"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-31 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2e4a62f831b6` · [字段定义](../../DATASET.md)*
