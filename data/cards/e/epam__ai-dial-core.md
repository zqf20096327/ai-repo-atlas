# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**DIAL 平台核心组件：为聊天/嵌入模型与应用提供统一 API**

DIAL 平台的主组件，以 HTTP 代理形式向不同的聊天补全与嵌入模型、助手及应用提供统一 REST API，基于 Java 25 与 Eclipse Vert.x 构建。README 给出自动生成的 OpenAPI 3.0 规范（含实验性端点标记）、Gradle 构建流程（需 GitHub Packages 凭据访问 JClouds 依赖）、运行方式，以及 Helm/Kubernetes 部署路径。配置分静态与动态两类，静态设置涵盖插件加载、多 HTTP 实例、出站代理、MCP 调用、分析日志采集与堆占比限制等大量参数。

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

- 以 HTTP 代理统一接入聊天补全与嵌入模型、助手及应用
- 自动生成 OpenAPI 3.0 规范并标记实验性端点（x-preview）
- 支持 Helm chart 部署到 Kubernetes（整套 DIAL 或仅 Core）
- 静态/动态双配置体系，含插件目录加载与细粒度分析日志控制

## 适用场景

- 在企业内部为多个模型和应用提供统一的 API 接入层
- 通过 Helm 将 DIAL 组件部署到 Kubernetes 集群
- 基于 OpenAPI 规范生成客户端或集成代码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.
> L82: You have the option to deploy the DIAL Core on the Kubernetes cluster by utilizing an _umbrella_ dial Helm chart, w

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 660 --> 665
    line [662, 661, 663, 662, 663, 664, 663, 663]
```

2026-11-02 662 → 2026-12-05 663（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f2aadd123ff3` · [字段定义](../../DATASET.md)*
