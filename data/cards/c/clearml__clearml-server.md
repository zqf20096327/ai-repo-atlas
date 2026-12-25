# clearml/clearml-server

⭐ 470 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/clearml/clearml-server) · [官网](https://clear.ml/docs) · 组织维护

**为团队自托管 ClearML 实验管理后端的服务**

ClearML Server 是 ClearML 平台的后端服务基础设施，包含实验管理 Web 应用（单页 UI）、记录与查询实验信息的 RESTful API，以及存储图像和模型的本地文件服务器，支持多用户协作管理实验。可通过 Docker、AWS EC2 AMI、GCP 自定义镜像或 Kubernetes（含 Helm）部署，占用 8080/8008/8081 端口或子域名配置；0.15 起内置 ClearML-Agent Services 容器，可在 services 队列运行长期任务（自动扩缩、控制器、超参优化等）。使用受 ClearML 服务条款约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供实验管理 Web UI、RESTful API 与本地文件服务器三组件
- 支持 Docker/AWS AMI/GCP 镜像/Kubernetes Helm 多种部署方式
- 内置 ClearML-Agent Services 容器运行长期任务（autoscaler、HPO、pipeline）
- 支持 Web 登录认证与无响应实验 watchdog 等可选项

## 适用场景

- 团队自托管 ClearML 替代官方免费托管服务
- 多成员协作记录、查询与浏览机器学习实验
- 在 services 队列运行自动扩缩与超参优化等长期任务

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L11: The **ClearML Server** is the backend service infrastructure for ClearML.
> L16: The **ClearML Server** contains the following components:
> L101: ClearML-Agent Services is an extension of ClearML-Agent that provides the ability to launch long-lasting jobs

## 星数曲线

```mermaid
xychart-beta
    title "clearml/clearml-server 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 468 --> 471
    line [469, 470, 470]
```

2026-11-26 469 → 2026-12-25 470（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5f879496933f` · [字段定义](../../DATASET.md)*
