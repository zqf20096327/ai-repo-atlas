# adaline/gateway

⭐ 611 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/adaline/gateway) · [官网](https://www.adaline.ai/docs) · 组织维护

**统一接口调用 300+ LLM 的本地 TypeScript SDK**

以 TypeScript SDK 形式提供的 LLM 接入层：统一封装多家提供商的聊天与嵌入模型调用，内部完成配置与消息格式在各提供商 schema 间的转换；内置批处理、指数退避重试、缓存、回调与 OpenTelemetry 支持，并允许通过插件扩展缓存、日志与 HTTP 客户端，可注册自定义提供商。运行时完全本地、非代理模式。核心包与各提供商包通过 npm 安装，提供商依赖为可选按需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口调用 300+ LLM，内部转换配置与消息 schema
- 内置批处理、重试、缓存、回调与 OpenTelemetry 集成
- 支持全兼容模型的 tool calling 与 reasoning 内容类型
- 支持即插即用自定义提供商，完全本地运行、非代理

## 适用场景

- 在多个 LLM 提供商之间以统一 API 编写应用代码
- 为 LLM 调用添加重试、缓存与遥测
- 接入本地或自定义的 OpenAI 兼容模型服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: The only fully local, production-grade Super SDK that provides a simple, unified, and powerful interface for calling
> L51: npm install @adaline/gateway @adaline/types

## 星数曲线

```mermaid
xychart-beta
    title "adaline/gateway 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 606 --> 612
    line [608, 607, 608, 609, 610, 611, 611]
```

2026-12-01 608 → 2026-12-30 611（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `951a1db593cf` · [字段定义](../../DATASET.md)*
