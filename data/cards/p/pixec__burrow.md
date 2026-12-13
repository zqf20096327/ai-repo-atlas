# pixec/burrow

⭐ 19 · Rust · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/pixec/burrow) · 组织维护

**在自有硬件上运行不可信代码的 MicroVM 沙箱**

Burrow 提供基于 MicroVM 的沙箱，用于在自己的硬件上隔离运行不可信代码，采用 Rust 编写（主题标签），AGPL-3.0 许可。提供 TypeScript 与 Python SDK，文档站点位于 burrow.pixec.net，GitHub 上发布 Releases 版本。主题标签包含 firecracker 与 nftables，表明其虚拟化与网络隔离技术路线；README 未给出安装命令与使用示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MicroVM 的不可信代码隔离沙箱
- 提供 TypeScript 与 Python SDK
- AGPL-3.0 开源许可并发布 Releases
- 主题标签含 firecracker、nftables、rust

## 适用场景

- 在自己服务器上安全运行来自外部的代码
- 为需要执行不可信代码的服务提供隔离环境

## 场景标签

 · 领域:安全/沙箱基础设施

## 证据(README 行号)

> L3: MicroVM sandboxes for untrusted code, run on your own hardware.
> L7: TypeScript SDK

## 星数曲线

```mermaid
xychart-beta
    title "pixec/burrow 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 12 --> 20
    line [13, 14, 16, 17, 18, 19, 19]
```

2026-12-05 13 → 2026-12-13 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `86d750b5a8dd` · [字段定义](../../DATASET.md)*
