# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**AI DIAL 核心组件：为各类模型与应用提供统一 API 的 HTTP 代理**

AI DIAL 的主组件，以 HTTP 代理形式为不同的 chat completion、embedding 模型、助手与应用提供统一 API，基于 Java 25 与 Eclipse Vert.x 构建。README 提供自动生成的 OpenAPI 3.0 规范（含 x-preview 标记的实验性端点）、Gradle 构建与运行命令、Helm/Kubernetes 部署方式，以及静态/动态两类配置：静态设置涵盖端口、插件加载、代理、分析日志收集等，并说明需 GitHub 凭据访问 JClouds 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 chat completion、embedding 模型、助手与应用提供统一 HTTP API
- 自动生成 OpenAPI 3.0 规范，实验性端点以 x-preview 标记
- 支持 Helm chart 部署到 Kubernetes（含 umbrella 全组件或仅 Core）
- 静态设置支持环境变量、设置文件与默认资源文件三级优先级

## 适用场景

- 为团队内多种 LLM 模型与应用提供统一接入层
- 在 Kubernetes 集群上以 Helm 部署 DIAL 组件
- 通过配置管理插件加载、API key 校验与分析日志收集

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-10"]
    y-axis "stars" 661 --> 665
    line [663, 662, 663, 664, 663, 663]
```

2026-11-11 663 → 2026-12-10 663（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `6b7e274c6f36` · [字段定义](../../DATASET.md)*
