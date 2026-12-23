# IronCoreLabs/ironcore-alloy

⭐ 32 · Rust · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/IronCoreLabs/ironcore-alloy) · [官网](https://ironcorelabs.com/) · 组织维护

**面向开发者的应用层加密 SDK，含向量加密**

Rust 编写的 Alloy SDK，将原 SaaS Shield TSC SDK 与 Cloaked AI 功能统一为单一库，支持标准、确定性、向量三种加密算法，用于保护应用处理的结构化/非结构化数据、数据库字段及向量数据库中的嵌入。提供 Java/Kotlin/Python/Rust 绑定（uniffi 生成）。向量加解密与查询生成需 IronCore 订阅租约（30 天试用含 10 万次操作），标准与确定性操作不计数；AGPL 使用需免费账户密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一标准、确定性与向量三种加密算法
- Java/Kotlin/Python/Rust 四语言绑定
- 订阅租约缓存与离线运行机制（租约失效后可继续运行至多 48 小时）
- 提供 Rust/Kotlin/Java/Python 基准测试与集成测试环境

## 适用场景

- 加密存入向量数据库的嵌入向量
- 为应用中的敏感字段添加应用层加密
- 在 SaaS 多租户场景下保护租户数据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: in a single library that you can include in your application. This library provides tools to encrypt data using
> L17: _standard_, _deterministic_, and _vector_ encryption algorithms.
> L45: `Standalone` requires an IronCore subscription to run. Construct it with a `SubscriptionConfiguration` holding your

## 星数曲线

```mermaid
xychart-beta
    title "IronCoreLabs/ironcore-alloy 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-24 32 → 2026-12-23 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `15782f108127` · [字段定义](../../DATASET.md)*
