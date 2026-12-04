# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**DIAL 平台核心组件：统一 API 接入聊天/嵌入模型与应用**

DIAL Core 是 AI DIAL 平台的主组件，以 HTTP 代理形式为不同的聊天补全、嵌入模型、助手与应用提供统一 API。基于 Java 25 与 Eclipse Vert.x 构建，自动从源码生成 OpenAPI 3.0 规范描述全部 REST 端点。配置分静态（启动时环境变量/文件）与动态（可热加载）两类，插件机制按目录模式加载插件代码。构建需 GitHub 凭据访问 JClouds 包，支持 Gradle 构建运行与 Kubernetes Helm 部署。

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

- 统一 API 代理聊天补全、嵌入模型、助手与应用
- 从源码自动生成 OpenAPI 3.0 规范
- 静态/动态双配置体系，支持运行时热加载与插件机制
- 提供 Helm chart 支持 Kubernetes 部署

## 适用场景

- 企业内部统一接入多种 LLM 与 AI 应用
- 在 Kubernetes 集群上部署 LLM 网关
- 为多模型服务提供统一的 REST API 入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L17: > Written in Java 25 and built on top of Eclipse Vert.x.

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 660 --> 665
    line [662, 661, 663, 662, 663, 664, 663]
```

2026-11-01 662 → 2026-12-04 663（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `7a0e397dac7d` · [字段定义](../../DATASET.md)*
