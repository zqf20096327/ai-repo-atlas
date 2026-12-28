# LabNow-ai/lab-foundation

⭐ 40 · Shell · BSD-3-Clause · 推送 2026-11-26 · [GitHub](https://github.com/LabNow-ai/lab-foundation) · [官网](https://labnow.ai) · 组织维护

**为 Agent 运行时提供可复用容器镜像栈的底层项目**

LabNow 背后的容器镜像基础仓库，将操作系统依赖、语言运行时与工作负载工具打包为可复用镜像，供平台作为 agent 执行环境启动或按需提供（EaaS）。镜像目录覆盖基础运行时（python/node/jdk/go/rust/julia 等）、数据科学栈、GPU 变体（torch/tf2/paddle/core-cuda）、PostgreSQL 及离线 Kubernetes 安装工具包。编排、会话生命周期、鉴权与沙箱安全策略明确不属于本仓库职责，由启动镜像的运行时或平台承担。镜像发布在 Quay.io 与 DockerHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供按用途分组的镜像目录：基础运行时、专注执行环境、广工具链、GPU 变体、数据库、K8s 工具
- 含 k3s-ctk/k0s-ctk 离线（air-gapped）安装资产镜像
- 支持通过 Dockerfile build-arg 与 profile 组合构建自定义 Python 环境
- GitHub Actions 工作流分四组构建并发布镜像

## 适用场景

- 给 agent 会话提供标准化、可复制的执行环境模板
- 搭建按需环境服务（EaaS）时作为底层镜像
- 为数据科学/NLP/CV 工作负载选用预装工具的 GPU 镜像
- 离线环境安装 k3s/k0s 时导出打包资产

## 场景标签

 · 领域:AI 基础设施/容器环境

## 证据(README 行号)

> L22: ## Reusable container environments for Agent Runtime, Sandbox, and Environment as a Service (EaaS)
> L24: Lab Foundation is the container image foundation behind LabNow. It packages operating-system dependencies, language
> L33: - **EaaS-ready substrate** — use the published images as templates for an environment service that provisions envir

## 星数曲线

```mermaid
xychart-beta
    title "LabNow-ai/lab-foundation 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-20", "2026-12-26", "2026-12-28"]
    y-axis "stars" 39 --> 43
    line [41, 42, 40, 40]
```

2026-11-29 41 → 2026-12-28 40（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f387a959a23e` · [字段定义](../../DATASET.md)*
