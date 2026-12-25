# autotraderuk/fastapi-mlflow

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/autotraderuk/fastapi-mlflow) · 组织维护

**给开发者提供 MLflow 模型的 FastAPI JSON API 封装**

Python 库，用 build_app 将本地或远程加载的 MLflow pyfunc 模型包装为 FastAPI 应用，提供 JSON 预测端点并自动生成可交互的 API 文档；支持通过 FastAPI Sub Applications 在同一服务中挂载多个模型，也可自定义预测端点的路由挂载位置。限制为仅支持简单数据类型的扁平 MLflow schema，不支持嵌套对象/数组字段。生产运行需另配 ASGI 服务器（如 Uvicorn/Hypercorn）。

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

- build_app 一行封装 MLflow pyfunc 模型为 JSON API
- 自动生成可交互的 API 文档页面
- 通过 FastAPI Sub Applications 挂载多个模型
- 支持自定义预测端点路由

## 适用场景

- 把训练好的 MLflow 模型快速暴露成 REST 预测接口
- 在同一 FastAPI 服务中托管多个模型
- 为模型服务生成可测试的 API 文档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Deploy mlflow models as JSON APIs using FastAPI with minimal new code.
> L37: from fastapi_mlflow.applications import build_app

## 星数曲线

```mermaid
xychart-beta
    title "autotraderuk/fastapi-mlflow 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cee0eb6b3925` · [字段定义](../../DATASET.md)*
