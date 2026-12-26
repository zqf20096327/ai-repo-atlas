# thecompez/ai-for-modern-cpp

⭐ 32 · CMake · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/thecompez/ai-for-modern-cpp) · 个人维护

**为 AI 编码 agent 提供现代 C++ 工程规范的知识库**

仓库原生形态的工程知识框架，供能读取仓库文件的编码 agent 使用：AGENTS.md 作为策略路由入口，docs/policy 提供稳定规则编号（性能 PERF、安全 SAFE、执行 EXE 等），配任务路由指南、正误示例、必须可构建的 C++26 参考代码与 agent 评测场景。采用 FAST/NORMAL/HIGH/ULTRA 执行强度分级，规定验证上限、发现预算与纠正次数，并要求基于证据的验收。README 明确它不是模型、运行时或编译器，不自动保证产出正确软件；基础用法无需构建参考项目或安装 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 路由的规范策略家族（PERF-001–041、SAFE-014–020、EXE-001–008 等）
- 四档执行强度：定义验证上限、发现预算（文件数/上下文字节）与纠正重试次数
- 必须可构建的 C++26 可执行参考代码与 agent 行为评测场景
- 跨会话 execute/resume 检查点恢复与可选 ORC 编排策略

## 适用场景

- 让编码 agent 按统一 C++20/26 工程规范改造既有代码库
- 新项目从零建立架构与内存安全策略基线
- 发布前按 HIGH/ULTRA 强度做深度审计与资格验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Use it with an agent that can read repository files; it is not a model,
> L113: This repository combines five forms of knowledge:
> L115: 1. **Rules** — stable, enforceable policy in `docs/policy/`, routed by `AGENTS.md`.

## 星数曲线

```mermaid
xychart-beta
    title "thecompez/ai-for-modern-cpp 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-26"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-11-27 27 → 2026-12-26 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b6ac5346b225` · [字段定义](../../DATASET.md)*
