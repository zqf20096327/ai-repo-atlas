# ultralytics/sdk

⭐ 30 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ultralytics/sdk) · [官网](https://platform.ultralytics.com/api/docs) · 组织维护 · 中文 README

**给开发者用的 Ultralytics Platform API 类型化 Python SDK**

Ultralytics Platform API 的官方 Python SDK，由固定版本的 OpenAPI 契约自动生成，提供同步与异步客户端、类型化响应、multipart 上传、重试、结构化 API 错误与上下文管理器清理。附带统一的 `ul` CLI，支持认证密钥管理（环境变量、yolo login 保存的密钥），并可通过 `ul cloud train/export/download/predict` 提交云端训练与预测任务。要求 Python >=3.11，唯一运行时依赖为 httpx2，不安装完整的 ultralytics 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从版本化 OpenAPI 契约生成的类型化同步/异步客户端
- 统一 `ul` CLI：认证管理、云端训练提交与结果下载
- 本地 .pt 权重与数据集路径自动上传至 Platform
- CI 从上游契约重新生成并校验版本一致性

## 适用场景

- 在 Python 中程序化调用 Ultralytics Platform 的资源接口
- 通过 CLI 把本地模型权重和数据集提交到云端训练
- 基于 Platform API 构建自动化视觉任务工作流

## 场景标签

 · 领域:开发者工具/API客户端

## 证据(README 行号)

> L14: Typed SDKs for the Ultralytics Platform API, generated from a pinned contract with Ultralytics OpenAPI. The interac
> L56: Use `ul cloud train model=yolo26n.pt data=ul://you/datasets/animals` to prepare and submit training with YOLO argum

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/sdk 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-20", "2026-12-23"]
    y-axis "stars" 18 --> 31
    line [19, 21, 24, 25, 29, 30, 30]
```

2026-11-24 19 → 2026-12-23 30（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f374b6d824ff` · [字段定义](../../DATASET.md)*
