# cav-re/silo

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cav-re/silo) · [官网](https://cav.re) · 个人维护

**在自有硬件上为零信任运行不可信代码提供 microVM 沙箱**

Cav Silo 是面向自有硬件的零信任 microVM 沙箱产品，用于隔离运行不可信代码。README 本身内容有限：说明产品定位（零信任、快速 microVM、自托管硬件）、提供 TypeScript 与 Python 两种 SDK、发布 Releases，完整文档托管于 cav.re。整体采用 Apache-2.0 许可，Python 与 TypeScript SDK 一并包含在该许可下，第三方声明收录于 NOTICE 文件。技术栈主题标签涉及 Firecracker、KVM、nftables、Rust 与 copy-on-write 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零信任 microVM 沙箱，运行不可信代码
- 提供 TypeScript 与 Python SDK
- Apache-2.0 许可，含 SDK 的许可与第三方声明说明
- 文档站点位于 cav.re

## 适用场景

- 在自有服务器上隔离执行不受信任的代码
- 为需要代码执行隔离的应用接入沙箱运行环境

## 场景标签

 · 领域:基础设施/安全隔离

## 证据(README 行号)

> L3: The zero-trust fast microVM sandboxes for untrusted code on your own hardware.
> L7: TypeScript SDK
> L8: Python SDK

## 星数曲线

```mermaid
xychart-beta
    title "cav-re/silo 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-19 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `f6232126e699` · [字段定义](../../DATASET.md)*
