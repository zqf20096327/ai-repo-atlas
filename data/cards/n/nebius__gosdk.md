# nebius/gosdk

⭐ 17 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nebius/gosdk) · [官网](https://nebius.com) · 组织维护

**Go 开发者访问 Nebius 云服务的 gRPC 客户端库**

面向 Nebius AI Cloud 的 Go 语言 SDK，基于 gRPC 构建，覆盖 Nebius API 仓库中定义的全部 API。提供 SDK 初始化、凭证授权（IAM Token 与服务账号两种方式，后者自动生成 JWT 并后台刷新 token）、资源的 Get/List/Create/Update/Delete 操作，异步操作通过 Wait 方法轮询至完成，List 支持分页与 Filter 迭代。要求 Go 1.24 及以上，MIT 许可。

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

- 基于 gRPC 覆盖 Nebius API 仓库全部 API
- IAM Token 与服务账号两种授权方式，后者自动刷新 token
- 异步操作 Wait 轮询机制，List 分页与 Filter 单循环迭代

## 适用场景

- 在 Go 程序中以代码方式管理 Nebius 云上的计算实例等资源
- 服务端到服务端的生产环境云资源自动化调用

## 场景标签

 · 领域:云计算/开发者工具

## 证据(README 行号)

> L3: The Nebius AI Cloud SDK for Go is a comprehensive client library for interacting with nebius.com services.
> L4: Built on gRPC, it supports all APIs defined in the Nebius API repository.

## 星数曲线

```mermaid
xychart-beta
    title "nebius/gosdk 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d61f22968259` · [字段定义](../../DATASET.md)*
