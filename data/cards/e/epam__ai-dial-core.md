# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**企业级 AI 网关，统一接入各类聊天与嵌入模型**

AI DIAL 平台的核心组件：以 HTTP 代理形式为聊天补全、嵌入模型、助手与应用提供统一 API，基于 Java 25 与 Eclipse Vert.x 构建。提供 OpenAPI 规范描述全部 REST 端点，支持静态/动态配置、插件加载、按请求 API key、组织单元共享、分析与追踪日志等。通过 Gradle 构建，可用 Helm chart 部署到 Kubernetes。面向需要集中管理多模型接入的企业/平台开发者。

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

- 为不同 chat completion 与 embedding 模型及应用提供统一 API 的 HTTP 代理
- 自动生成 OpenAPI 3.0 规范，含实验性 preview 端点标记
- 静态/动态双配置体系与插件目录加载机制
- 支持 Kubernetes Helm 部署与细粒度分析日志配置

## 适用场景

- 在企业内部用单一 API 网关接入多家模型与应用
- 在 Kubernetes 上统一部署管理 AI 模型服务
- 对模型调用做 API key、配额与审计日志管控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-13"]
    y-axis "stars" 661 --> 665
    line [663, 662, 663, 664, 663, 663]
```

2026-11-14 663 → 2026-12-13 663（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `555072b1f172` · [字段定义](../../DATASET.md)*
