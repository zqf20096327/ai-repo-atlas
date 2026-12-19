# aseelert/watsonx-openai-api

⭐ 14 · Python · MIT · 推送 2026-01-30 · [GitHub](https://github.com/aseelert/watsonx-openai-api) · 个人维护

**将 OpenAI 格式请求转发到 IBM watsonx.ai 的 FastAPI 网关**

基于 FastAPI 的 API 网关应用：接收 OpenAI 风格的 /v1/completions 请求并转发到 IBM watsonx.ai 模型，使依赖 OpenAI completions 端点的现有应用无需改写代码即可调用 watsonx.ai 的文本生成。需配置 IBM Cloud IAM key、Project ID 与区域（支持 us-south/eu-gb/jp-tok/eu-de）四个环境变量，且 watsonx 项目须关联 Watson Machine Learning 实例。支持本地 uvicorn 运行或 Docker 部署，另含与 Red Hat InstructLab 数据生成配合使用的示例，并通过 /v1/models 暴露可用模型列表。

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

- 转发 OpenAI 风格 /v1/completions 请求至 watsonx.ai 模型
- 支持 prompt、max_tokens、temperature 等 OpenAI 参数
- 提供 Docker Hub 镜像与本地构建镜像两种部署方式
- 通过 /v1/models 端点查询 watsonx.ai 实例的模型列表

## 适用场景

- 让已有调用 OpenAI completions 接口的旧代码改用 watsonx.ai
- 在 Red Hat InstructLab 数据生成流程中接入 watsonx.ai 端点
- 以容器方式在本地或 IBM Cloud 环境运行 watsonx.ai 接入网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: This repository hosts a **FastAPI** application that forwards requests in the OpenAI-style `/v1/completions` format 
> L40: This gateway provides a bridge between OpenAI’s API format and watsonx.ai, allowing you to:
> L193: This gateway mimics the OpenAI `/v1/completions` endpoint while forwarding requests to IBM watsonx.ai. It supports

## 星数曲线

```mermaid
xychart-beta
    title "aseelert/watsonx-openai-api 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-17 14 → 2026-12-19 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4fd4703d3770` · [字段定义](../../DATASET.md)*
