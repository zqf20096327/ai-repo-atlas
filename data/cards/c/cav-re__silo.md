# cav-re/silo

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cav-re/silo) · [官网](https://cav.re) · 组织维护

**自有硬件上运行不可信代码的零信任 microVM 沙箱**

基于 microVM 的沙箱运行时，面向在自有硬件上执行不可信代码的场景，宣称零信任与快速启动特性。README 表明提供 TypeScript 与 Python 两种 SDK，采用 Rust 与 Firecracker/KVM 相关技术栈（据主题标签），文档托管在 cav.re，代码以 AGPL-3.0 许可发布，通过 Releases 分发。README 内容精简，细节以官方文档为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 TypeScript 与 Python 双语言 SDK
- 基于 microVM 的沙箱隔离机制
- 支持在自有硬件上运行
- AGPL-3.0 开源许可并提供 Releases

## 适用场景

- 在自己的服务器上安全执行不可信代码
- 为 AI 应用的代码执行环节提供隔离运行环境
- 构建多租户代码执行基础设施

## 场景标签

 · 领域:开发基础设施/安全沙箱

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c4064544e4ba` · [字段定义](../../DATASET.md)*
