# cedana/cedana-cli

⭐ 60 · Go · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/cedana/cedana-cli) · [官网](https://docs.cedana.ai) · 组织维护

**开发者试验 Cedana 检查点迁移服务的 CLI 工具**

Cedana 框架的命令行客户端，面向开发者提供对其系统的试验入口。核心机制是基于 checkpoint/restore 将工作负载在机器与云之间迁移；从源码用 make 构建安装，运行需配置服务 URL 与 auth token。旧版自带的自助式工具已退役，需回退到 <=v0.2.8 版本使用；官方转向托管平台，需联系创始人获取。文档仍在编写中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 checkpoint/restore 实现跨机器、跨云的工作负载迁移
- 托管平台提供生命周期管理、策略系统与自动迁移
- 旧版本（<=v0.2.8）可自助启动实例并跨 AWS、Paperspace 等供应商选择实例
- 支持部署 PyTorch 训练、webservice、物理仿真等类型任务到 kubernetes

## 适用场景

- 在不同机器和云之间迁移计算任务而不中断
- 在 kubernetes 上部署和管理训练或服务类作业
- 接入 Cedana 托管平台试用检查点自动迁移

## 场景标签

 · 领域:计算基础设施/负载迁移

## 证据(README 行号)

> L3: Cedana is a framework for the democritization and (eventually) commodification of compute. We achieve this by levera
> L35: - Deploy and manage any kind of job, whether a pyTorch training job, a webservice or a multibody physics simulation

## 星数曲线

```mermaid
xychart-beta
    title "cedana/cedana-cli 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-23"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-16 60 → 2026-12-23 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `49c43d1d6154` · [字段定义](../../DATASET.md)*
