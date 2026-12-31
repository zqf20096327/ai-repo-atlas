# cubert-hyperspectral/cuvis-ai

⭐ 21 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cubert-hyperspectral/cuvis-ai) · [官网](https://docs.cuvis.ai/) · 组织维护

**给开发者构建高光谱视频实时 AI 处理管线的模块化框架**

开源可扩展框架，用于搭建处理高光谱视频数据的 AI 管线：处理与结构化光谱数据、训练与应用机器学习模型、可视化结果并部署到实时环境。管线由可复用模块化节点构成，支持自定义插件与外部集成。项目拆分为三个仓库：core 提供节点基类与管线编排，schemas 提供共享 Protobuf/gRPC 定义，本仓库为目录仓库，内置 160+ 节点（异常检测、预处理、波段选择等）。数据读取在独立 dataloader 插件中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 160+ 内置节点：异常检测、预处理、波段选择等
- 模块化节点插件系统，可扩展外部集成
- 支持实时环境部署与两阶段训练
- gRPC 服务与 Protobuf schema 跨仓库共享

## 适用场景

- 搭建高光谱视频的实时异常检测管线
- 对高光谱数据做预处理与波段选择分析
- 训练并部署自定义机器学习模型到边缘/实时场景

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: CUVIS.AI is an opensource and extensible framework for building AI powered processing pipelines for hyperspectral v
> L13: Pipelines are built from reusable modular nodes and can be extended with custom plugins or external integrations.
> L22: |`cuvis-ai-core`|Framework: base `Node` class, pipeline orchestration, two-phase training, gRPC services, plugin sy

## 星数曲线

```mermaid
xychart-beta
    title "cubert-hyperspectral/cuvis-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-02 20 → 2026-12-31 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `786e0ae907be` · [字段定义](../../DATASET.md)*
