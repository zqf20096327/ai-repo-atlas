# lanesket/underkill-agent

⭐ 4 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lanesket/underkill-agent) · [官网](https://lanesket.xyz/playground/underkill) · 个人维护

**Rust 编写的极简 agent 运行环，129 行核心可修改与基准测试**

以 Rust 实现的 CLI 形式 agent harness，prompt、循环与工具定义集中在单文件中，便于修改与实验对比。模型可回答问题、通过 bash 执行命令、调用 compact 将先前消息替换为其摘要；完整会话保存在磁盘上，支持恢复会话与切换模型。通过 Chat Completions 兼容端点接入模型，提供 prebuilt 二进制与 cargo 源码安装两种途径；作者附 SWE-bench Verified Mini 与启动性能基准数据。注意 bash 以用户权限运行且无沙箱。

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

- 129 行核心，prompt/循环/工具定义集中于单文件
- 支持 bash 工具与 compact 摘要压缩上下文，会话持久化到磁盘
- 附 SWE-bench Verified Mini（50 题）与启动延迟/内存基准数据
- CLI 编译产物 0.93 MiB，GitHub Releases 提供 prebuilt 二进制

## 适用场景

- 测试自己的 agent 循环与工具设计想法
- 在 SWE-bench 等基准上对比不同模型/harness 的表现
- 作为可修改的最小骨架接入 Chat Completions 兼容端点

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: Underkill is a minimal agent harness in Rust with a 129-line core you can modify and benchmark.
> L7: The model can answer, run a command with `bash`, or call `compact` to replace earlier messages with its own summary.
> L23: |Endpoint|Environment variables|

## 星数曲线

```mermaid
xychart-beta
    title "lanesket/underkill-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `af550fdffc9d` · [字段定义](../../DATASET.md)*
