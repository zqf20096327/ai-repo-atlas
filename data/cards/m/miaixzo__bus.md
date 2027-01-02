# miaixzo/bus

⭐ 792 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/miaixzo/bus) · [官网](https://miaixz.org) · 个人维护 · 中文 README

**面向 Java 企业的应用/服务总线框架，含 AI 模块**

基于 Java 21+ 的轻量级企业应用/服务框架，提供 30+ 可单独采用、按需组合的模块：统一认证（OIDC/OAuth2/SAML）、分布式缓存、限流、任务调度、网关、支付聚合、对象存储、文档处理等。AI 相关能力包括：将 LLM、MCP 与 Prompt 管理纳入服务治理（bus-cortex 注册/配置中心提供 API/MCP/Prompt 条目）、bus-metrics 的 LLM 可观测性、bus-opencv 封装 OpenCV 的图像识别/人脸检测。通过 Maven/Gradle 依赖或直接下载 JAR 使用；bus-tracer 模块尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 可独立采用的企业级 Java 服务组件（bus-all 聚合或按模块引入）
- bus-cortex 统一注册/配置中心，管理 API/MCP/Prompt 条目
- bus-opencv 封装 OpenCV 提供图像识别/人脸检测/视频分析
- 支持 Java 8/17/21 多版本线（5.x/6.x/8.x），含 GraalVM 元数据模块

## 适用场景

- 为 Java 企业应用补充认证、缓存、限流、支付等通用服务能力
- 在现有业务服务中接入 LLM/MCP 与 Prompt 治理
- 需要图像识别与 OCR 能力的 Java 后端项目
- 构建 Spring Boot 微服务并统一依赖与配置管理

## 场景标签

`LLM 可观测性` `人脸识别` `OCR` · 领域:评测与运维

## 证据(README 行号)

> L26: Bus (Enterprise Application/Service Bus) is a lightweight Java framework for enterprise applications and services.
> L32: Bus brings large language models (LLMs), the Model Context Protocol (MCP), and prompt management into enterprise
> L60: |[√]|bus-cortex|Unified registry and configuration center for API/MCP/Prompt entries, with health probing and space

## 星数曲线

```mermaid
xychart-beta
    title "miaixzo/bus 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 791 --> 797
    line [796, 794, 793, 792, 792]
```

2026-12-04 796 → 2027-01-02 792（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `397509a590ec` · [字段定义](../../DATASET.md)*
