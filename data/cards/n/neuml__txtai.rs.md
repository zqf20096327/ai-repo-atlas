# neuml/txtai.rs

⭐ 114 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/neuml/txtai.rs) · 组织维护

**txtai 语义搜索/LLM 编排框架的 Rust 客户端**

为 txtai API 提供 Rust 绑定的客户端库：txtai 是覆盖语义搜索、LLM 编排与语言模型工作流的一体化框架，本仓库使 Rust 项目可通过 Cargo 依赖接入 txtai api 实例，依赖 tokio 进行异步 IO。示例目录提供抽取式问答、零样分类标注、管道工作流等用例，需先运行一个 txtai api 实例后通过 cargo 运行示例。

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

- 通过 Cargo.toml 添加依赖接入 txtai API
- 提供抽取式问答、零样分类、管道工作流等示例
- 基于 tokio 的异步 IO 客户端

## 适用场景

- 在 Rust 项目中调用 txtai 的语义搜索能力
- 通过 Rust 客户端运行 txtai 的问答与标注管道
- 运行示例了解 txtai 功能概览

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: Rust client for txtai
> L16: txtai is an all-in-one AI framework for semantic search, LLM orchestration and language model workflows.
> L18: This repository contains Rust bindings for the txtai API.

## 星数曲线

```mermaid
xychart-beta
    title "neuml/txtai.rs 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 113 --> 115
    line [114, 114]
```

2026-11-27 114 → 2026-12-26 114（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `525b44521230` · [字段定义](../../DATASET.md)*
