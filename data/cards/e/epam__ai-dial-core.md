# epam/ai-dial-core

⭐ 663 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/epam/ai-dial-core) · [官网](https://dialx.ai) · 组织维护

**面向企业部署的 LLM 统一 API 网关（AI DIAL 核心组件）**

AI DIAL 的核心组件，以 HTTP 代理形式为聊天补全、嵌入模型、助手与应用提供统一 API。用 Java 25 与 Eclipse Vert.x 构建，自动生成 OpenAPI 3.0 规范描述全部 REST 端点。配置分静态（环境变量/设置文件）与动态（可热加载的 config 文件）两层，支持多 HTTP 实例、虚拟线程、插件加载、按请求 API key、Redis 使用统计与分析日志（含敏感头部过滤与堆占比限制）。构建需 GitHub Packages 凭证，可用 Gradle 运行或 Helm 部署到 Kubernetes。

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
- 自动生成 OpenAPI 3.0 规范，含实验性端点标记
- 静态/动态双配置层，动态配置可按间隔热加载
- Helm chart 部署到 Kubernetes（含 umbrella chart 与独立 Core chart）

## 适用场景

- 在 Kubernetes 上集中暴露多个模型与 AI 应用
- 为内部平台提供统一的 LLM API 入口与鉴权
- 需要分析日志、用量追踪的企业级模型网关场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: > HTTP Proxy provides unified API to different chat completion and embedding models and applications.
> L64: Build the project with Gradle and Java 25:
> L82: You have the option to deploy the DIAL Core on the Kubernetes cluster by utilizing an _umbrella_ dial Helm chart, w

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-core 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-18", "2026-12-24"]
    y-axis "stars" 661 --> 665
    line [663, 662, 663, 664, 663, 662, 663]
```

2026-11-25 663 → 2026-12-24 663（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3067e905d7d3` · [字段定义](../../DATASET.md)*
