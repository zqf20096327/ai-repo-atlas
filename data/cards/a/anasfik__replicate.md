# anasfik/replicate

⭐ 10 · Dart · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anasfik/replicate) · [官网](https://pub.dev/packages/replicate) · 个人维护

**Dart/Flutter 的 Replicate HTTP API 非官方客户端**

社区维护的 Replicate HTTP API 客户端库，非官方 SDK。通过统一预测端点运行社区模型版本与官方模型，提供类型化预测、分页、无重叠轮询、同步等待与 SSE 输出流式传输；覆盖模型、版本、集合、部署、训练、文件、账户、硬件等 26 条路径与 36 个 HTTP 操作。支持实例级凭据、注入 HTTP 客户端与无网络确定性测试。要求 Dart 3.3+；API token 须置于服务器端，Flutter 端需经自建后端代理转发，SDK 不自动重试变更请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化预测、分页、轮询与 SSE 流式输出
- 覆盖公开 OpenAPI schema 的 26 条路径与 36 个 HTTP 操作
- 实例级凭据、注入 HTTP 客户端与确定性无网络测试
- tokenless 代理模式面向 Flutter Web 与移动端

## 适用场景

- 在 Dart/Flutter 应用中调用 Replicate 上的模型生成预测结果
- 从后端服务管理 Replicate 部署、训练与文件
- 在 Flutter 端经自建代理以流式方式接收模型输出

## 场景标签

 · 领域:LLM/模型服务基础设施/SDK

## 证据(README 行号)

> L3: Community-maintained client for the Replicate HTTP API. Not an official Replicate SDK.
> L5: - Run community model versions and official models through the unified prediction endpoint, or use dedicated officia
> L6: - Typed predictions, pagination, non-overlapping polling, synchronous request waits and SSE output streaming.

## 星数曲线

```mermaid
xychart-beta
    title "anasfik/replicate 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9e20c57d0efc` · [字段定义](../../DATASET.md)*
