# BusySloths/mlox

⭐ 16 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BusySloths/mlox) · [官网](https://busysloths.github.io/mlox/) · 组织维护

**自托管基础设施平台：统一部署管理服务器与服务**

MLOX 是一个面向自有基础设施的平台，通过 CLI 与 TUI 操作同一配置驱动核心：管理服务器，搭建 Docker 与 Kubernetes 集群，部署开源服务（数据库、工作流、实验跟踪、模型服务、监控），集中管理密钥并自动连接服务依赖。服务器与服务均以 YAML 配置加 Python 类描述，可经插件入口扩展。附带加密项目文件内保存笔记、Wiki、看板等项目知识，以及用于调查运维证据的 advisory agent 工作区。当前处于活跃开发阶段，经 PyPI 包 busysloths-mlox 提供，采用 MIT 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI/TUI 操作同一配置驱动的管理核心
- 服务器与服务以 YAML+Python 类描述，支持插件扩展
- 部署 Docker/Kubernetes 与模型服务、实验跟踪等服务
- 加密项目文件保存项目知识与运维证据

## 适用场景

- 在自己的服务器上自托管部署和管理服务
- 统一管理数据库、工作流、模型服务及其依赖连接
- 为小型团队搭建单机或多节点 Kubernetes 环境

## 场景标签

 · 领域:基础设施管理/MLOps

## 证据(README 行号)

> L18: MLOX brings the infrastructure around your product into one connected system. It manages servers, sets up Docker an
> L20: Use the CLI or TUI to operate the same configuration-driven core. Keep project knowledge alongside infrastructure, 
> L51: |**AI & Operations**|Observe workload runs, keep incident evidence, plan work, and consult advisory agent workspace

## 星数曲线

```mermaid
xychart-beta
    title "BusySloths/mlox 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-19", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0dbc653b2963` · [字段定义](../../DATASET.md)*
