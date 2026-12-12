# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**面向企业的 LLM 网关：统一 API 接入聊天/嵌入模型与应用**

DIAL Core 是 AI DIAL 平台的主组件，以 HTTP Proxy 形式为聊天补全、嵌入模型、助手与应用提供统一 API，基于 Java 25 与 Eclipse Vert.x 实现。README 提供自动生成的 OpenAPI 3.0 规范、Gradle 构建与运行步骤、Kubernetes Helm 部署方式，以及静态/动态两类配置：环境变量、设置文件与默认资源文件按优先级生效，配置项覆盖插件加载、API key、分析日志收集、请求体堆内存上限等。构建需配置 GitHub Packages 凭据（read:packages 权限）以拉取 JClouds 依赖。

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

- 为聊天补全、嵌入模型、助手与应用提供统一 HTTP API
- 自动生成 OpenAPI 3.0 规范，预览端点以 x-preview 标记
- 支持 Helm chart 部署到 Kubernetes（完整版或仅 Core）
- 静态/动态配置体系：环境变量、设置文件、默认资源文件按优先级生效

## 适用场景

- 为企业内部多个 LLM 模型与应用提供统一 API 网关
- 在 Kubernetes 集群上部署 DIAL 平台组件
- 通过配置管理插件加载、API key 校验与分析日志收集

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.
> L82: You have the option to deploy the DIAL Core on the Kubernetes cluster by utilizing an _umbrella_ dial Helm chart, w

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-12"]
    y-axis "stars" 661 --> 665
    line [663, 662, 663, 664, 663, 663]
```

2026-11-13 663 → 2026-12-12 663（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `6fadc58f2183` · [字段定义](../../DATASET.md)*
