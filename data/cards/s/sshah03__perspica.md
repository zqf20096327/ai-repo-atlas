# sshah03/perspica

⭐ 46 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sshah03/perspica) · [官网](https://sshah03.github.io/perspica/) · 个人维护

**本地 Git 代码审查工具，按意图理解改动并支持合并前测验**

perspica 是本地运行的 Git 代码审查工具，从入口点出发追踪被改函数之间的调用链，标记 diff 之外的问题（如函数新增必需参数后调用方未更新），并折叠纯格式化、注释类改动。支持终端与浏览器查看器、GitHub PR 审查与 GitHub Action（不调用模型）。可选 LLM 功能：Analyze 按意图分组改动、Learn 讲解概念并附小测验、Decisions 读取 Claude Code/Codex 本地会话区分人机决策。核心功能无需 LLM 与 API key。支持 12 种语言，其他语言按普通行 diff 展示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追踪改动函数间的调用链并标记 diff 外的破坏性引用
- 可选 LLM 功能：按意图总结、概念讲解与测验、读取 coding agent 会话
- GitHub Action 对每个 PR 运行且不使用模型
- 终端与浏览器两种查看方式，无需安装可试用查看器

## 适用场景

- 合并 PR 前检查函数签名变更后未更新的调用方
- 通过 Learn 小测验理解改动背后的概念
- 在 PR 上自动标记改动可能破坏的调用与引用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: It runs in your terminal or browser and doesn't need an LLM or API key.

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/perspica 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 41 --> 47
    line [42, 43, 42, 44, 46, 46]
```

2026-11-23 42 → 2026-12-22 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3f0c8eba889c` · [字段定义](../../DATASET.md)*
