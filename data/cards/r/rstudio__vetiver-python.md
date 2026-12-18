# rstudio/vetiver-python

⭐ 71 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/rstudio/vetiver-python) · [官网](https://rstudio.github.io/vetiver-python/stable/) · 组织维护

**给开发者提供模型版本化、部署与监控的 Python 工具**

vetiver 提供 Python 工具链，对训练好的模型执行版本管理、共享、部署与监控。函数负责记录与校验模型输入数据原型，并从远程 API 端点做预测。通过泛型函数机制扩展，可支持多种模型类型，另有 R 版本。模型以 VetiverModel 对象封装，可写入 pins 板（本地/S3/Connect 等）做版本化存储，经 VetiverAPI（FastAPI 扩展）部署为服务，用 app.run() 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VetiverModel 对象收集存储、版本化与部署所需信息
- 通过 pins 板（本地/S3/Connect）进行版本化写入
- VetiverAPI 基于 FastAPI 扩展提供部署服务
- 泛型机制支持自定义模型处理器

## 适用场景

- 对训练好的 scikit-learn/torch 模型做版本管理
- 把模型快速部署为 API 服务
- 从远程端点调用模型预测并校验输入原型

## 场景标签

`MLOps` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: The goal of vetiver is to provide fluent tooling to version, share, deploy, and monitor a trained model. Functions h
> L56: You can **deploy** your pinned `VetiverModel()` using `VetiverAPI()`, an extension of FastAPI.

## 星数曲线

```mermaid
xychart-beta
    title "rstudio/vetiver-python 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-19 71 → 2026-12-18 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8fedb45f4195` · [字段定义](../../DATASET.md)*
