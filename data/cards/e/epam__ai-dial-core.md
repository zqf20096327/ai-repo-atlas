# epam/ai-dial-core

⭐ 662 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**面向开发者的 LLM 网关，统一代理聊天/嵌入模型与应用 API**

DIAL Core 是 AI DIAL 平台的主组件，以 HTTP 代理形式为不同的聊天补全模型、嵌入模型、助手与应用提供统一 API。基于 Java 25 与 Eclipse Vert.x 构建，自动生成 OpenAPI 3.0 规范描述全部 REST 端点。支持静态设置（环境变量/配置文件）与动态设置双轨配置，含插件加载、每请求 API key、分析日志（claims/headers 采集及敏感数据控制）等机制。构建需 GitHub 凭据访问 JClouds 包，可经 Gradle 运行或 Helm 部署到 Kubernetes。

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

- 为聊天补全与嵌入模型、助手、应用提供统一 HTTP API
- 自动生成 OpenAPI 3.0 规范，实验端点以 x-preview 标记
- 静态与动态双轨配置，支持插件目录加载与热重载
- 提供 Helm chart 部署到 Kubernetes（含 umbrella chart）

## 适用场景

- 企业内为多个 LLM 模型与应用暴露统一 API 入口
- 在 Kubernetes 上集中部署和管理 DIAL 组件栈
- 需要 API key、角色共享与分析日志治理的 LLM 接入层

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.
> L82: You have the option to deploy the DIAL Core on the Kubernetes cluster by utilizing an _umbrella_ dial Helm chart, w

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-20"]
    y-axis "stars" 661 --> 665
    line [663, 662, 663, 664, 663, 662, 662]
```

2026-11-21 663 → 2026-12-20 662（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6115b2d27368` · [字段定义](../../DATASET.md)*
