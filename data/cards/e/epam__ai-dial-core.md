# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**DIAL 平台核心组件：为聊天补全、嵌入模型与应用提供统一 API 的 HTTP 代理**

AI DIAL 的主组件，以 HTTP Proxy 形式向不同 chat completion 与 embedding 模型、助手及应用提供统一 REST API；基于 Java 25 与 Eclipse Vert.x 构建。README 给出 OpenAPI 3.0 规范（由 openapi-generator 模块自动生成，含预览端点标记机制）、构建需配置 GitHub Packages 凭据访问 JClouds 依赖、Gradle 构建/运行方式、Kubernetes Helm 部署（含 umbrella chart 与仅 Core 的 chart），以及大量静态设置项（插件加载、多实例 HTTP server、出站代理、analytics 采集与体量限制等）和动态配置热加载机制。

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

- 向不同 chat completion 与 embedding 模型及应用程序提供统一 API
- 自动生成 OpenAPI 3.0 规范，预览端点以 x-preview 扩展标记
- 支持 Helm 部署到 Kubernetes（umbrella chart 或仅 Core 的 chart）
- 静态设置 + 动态配置热加载，插件目录机制（Preview）

## 适用场景

- 为组织内多种模型和应用架设统一 API 网关
- 在 Kubernetes 集群部署 DIAL 平台核心
- 基于 OpenAPI 规范生成客户端或对接 DIAL REST 接口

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-24", "2026-12-30"]
    y-axis "stars" 661 --> 665
    line [663, 664, 663, 662, 663, 663]
```

2026-12-01 663 → 2026-12-30 663（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `28ca7fac3e49` · [字段定义](../../DATASET.md)*
