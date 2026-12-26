# microsoft/azureml-inference-server

⭐ 28 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/microsoft/azureml-inference-server) · 组织维护

**将机器学习模型暴露为 HTTP 端点的 Python 推理服务器**

azureml-inference-server-http 是一个 Python 包，封装 Flask/Sanic 服务器代码，用于对已部署模型进行 HTTP 推理：请求到达服务器后运行用户提供的代码与用户模型交互。该服务器包含在 Azure ML 生态大多数预构建推理镜像中，是基础镜像的主要组件。要求 Python 3.11 及以上（CI 测试 3.11/3.12），安装后提供 azmlinfsrv 命令验证。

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

- 将用户模型封装为 HTTP 端点提供推理服务
- 封装 Flask/Sanic 服务器为单一 Python 包
- 内置于 Azure ML 预构建推理 Docker 镜像中
- 安装后提供 azmlinfsrv 命令行工具

## 适用场景

- 在 Azure ML 上部署模型并暴露推理端点
- 本地启动 HTTP 服务器测试模型推理代码
- 基于 Azure ML 基础镜像构建自定义推理环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: The HTTP server is the component that facilitates inferencing to deployed models. Requests made to the HTTP server r
> L4: This server is used with most images in the Azure ML ecosystem, and is considered the primary component of the base 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/azureml-inference-server 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-27 28 → 2026-12-26 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6055860d1bd0` · [字段定义](../../DATASET.md)*
