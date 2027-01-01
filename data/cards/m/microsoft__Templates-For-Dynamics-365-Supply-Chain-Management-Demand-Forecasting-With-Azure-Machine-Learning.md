# microsoft/Templates-For-Dynamics-365-Supply-Chain-Management-Demand-Forecasting-With-Azure-Machine-Learning

⭐ 17 · PowerShell · MIT · 推送 2026-11-27 · [GitHub](https://github.com/microsoft/Templates-For-Dynamics-365-Supply-Chain-Management-Demand-Forecasting-With-Azure-Machine-Learning) · 组织维护

**在 Azure ML 中生成需求预测并接入 Dynamics 365 SCM 的模板脚本**

微软提供的模板脚本与设置指南：运行 quick_setup.ps1 在 Azure 订阅中创建/复用 Azure ML 工作区、存储、datastore、计算资源，并部署一个 Azure Function 中继——因 Supply Chain Management 的连接器调用 v1 发布管道 REST 端点而 SDK v2 不再暴露该端点类型，中继将 D365 请求转换为 v2 管道。管道用 Python 与 R 脚本并行执行预测。前提为 PowerShell 5.1/7、Azure CLI 及其 ml v2 扩展，以及具备相应权限的 Azure 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 PowerShell 脚本完成 Azure ML 工作区、存储与计算的资源准备
- Azure Function 中继桥接 D365 v1 连接器与 AML SDK v2 管道
- 支持新建安装与更新既有中继两种流程，脚本幂等可重跑
- 管道含并行作业与 R 预测脚本（forecast.r）及 Python 入口 shim

## 适用场景

- 为 Dynamics 365 供应链管理启用基于 Azure ML 的需求预测
- 将旧有 AML SDK v1 预测部署迁移到 SDK v2 管道
- 以脚本化方式在企业 Azure 订阅中自动化部署预测基础设施

## 场景标签

 · 领域:企业供应链/需求预测

## 证据(README 行号)

> L3: This repository contains template scripts that you can use to set up your Azure environment to generate demand forec
> L54: Supply Chain Management's demand forecasting connector calls an Azure Machine Learning **v1 published-pipeline REST
> L63: New relay Function apps use Python 3.12; rerunning setup does not change an existing app's Python version. The pipe

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Templates-For-Dynamics-365-Supply-Chain-Management-Demand-Forecasting-With-Azure-Machine-Learning 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `11a462e9feb8` · [字段定义](../../DATASET.md)*
