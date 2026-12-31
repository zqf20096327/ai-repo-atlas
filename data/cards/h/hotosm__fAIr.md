# hotosm/fAIr

⭐ 164 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hotosm/fAIr) · [官网](https://hotosm.github.io/fAIr/) · 组织维护

**人道制图者的地理 AI 模型运行与微调平台**

由 Humanitarian OpenStreetMap Team 开发的 AI 辅助制图工具：制图者选择地理 AI 模型，在感兴趣区域上运行推理、验证结果，并用本地样本微调生成区域模型。后端为 Django REST API，编排 ZenML 流水线与 STAC 目录，通过 fair-py-ops 管理，产物存于 MinIO/S3；前端为 React 单页应用。输出以开放数据层发布到 Humanitarian Data Exchange 与 Hugging Face；不负责将 AI 结果直接汇入 OpenStreetMap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型选择→区域推理→验证→本地微调的完整工作流
- 输出作为开放数据层发布至 HDX 与 Hugging Face
- 后端编排 ZenML 流水线与 STAC 目录，产物存 MinIO/S3
- 提供 Helm chart 用于生产部署

## 适用场景

- 在本地兴趣区运行地理 AI 模型提取要素
- 用本地标注样本微调出区域专用模型
- 将 AI 生成的制图要素作为开放数据层发布

## 场景标签

`微调` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: fAIr connects mappers with geo-AI models they can run and adapt in their own area. It is a shared collection of mod
> L41: `backend/` holds the Django REST API. Its apps cover accounts, datasets, the model registry (base models and local 

## 星数曲线

```mermaid
xychart-beta
    title "hotosm/fAIr 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 161 --> 165
    line [162, 163, 164]
```

2026-12-02 162 → 2026-12-31 164（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3d5d59c20d86` · [字段定义](../../DATASET.md)*
