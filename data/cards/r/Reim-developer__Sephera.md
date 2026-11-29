# Reim-developer/Sephera

⭐ 78 · Rust · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Reim-developer/Sephera) · [官网](https://sephera.vercel.app) · 个人维护

**给开发者回答“改这个文件会影响什么”的依赖分析 CLI**

Rust 编写的命令行工具：从代码真实 import 构建依赖图，提供反向依赖影响分析（impact 命令）、循环依赖检测，并生成按 token 预算裁剪的上下文包供 LLM 使用。内置 MCP server，可被支持 MCP 的 AI 客户端接入。通过 cargo、git clone 源码构建或预编译二进制安装，采用 GPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于真实 import 构建依赖图的反向依赖影响分析
- 循环依赖检测
- token 预算控制的上下文包生成
- 内置 MCP server 供 AI 客户端接入

## 适用场景

- 重构前查看某个文件被哪些代码依赖
- 检查代码库中的循环依赖
- 为 LLM 准备预算内的代码上下文

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L5: Sephera builds a real dependency graph from your actual imports and answers: what breaks if I change this file?
> L25: Prebuilt binaries: https://github.com/Reim-developer/Sephera/releases

## 星数曲线

```mermaid
xychart-beta
    title "Reim-developer/Sephera 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-29"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-10-27 77 → 2026-11-29 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c41fd372c5de` · [字段定义](../../DATASET.md)*
