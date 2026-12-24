# sshah03/perspica

⭐ 46 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sshah03/perspica) · [官网](https://sshah03.github.io/perspica/) · 个人维护

**本地 Git 代码变更审查工具：追踪调用影响并辅助理解**

perspica 是一个本地运行的 Git 代码审查工具，识别代码变更内容并追踪变更函数之间的调用关系，可标记 diff 中不可见的问题，如函数新增必选参数后调用方未更新。支持在终端或浏览器中查看，预览功能可运行变更前后的版本并对比输出差异。核心分析无需 LLM 或 API key；可选 LLM 功能提供变更意图分组摘要、概念讲解与测验，以及区分人工与 coding agent 决策的会话读取。提供 GitHub Action 在每个 PR 上运行检查，支持 12 种编程语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 追踪变更函数间的调用链并标记 diff 不可见的破坏（签名不匹配、引用失效、未使用代码）
- Preview 运行变更前后版本并对比页面/API/命令输出，不消耗 token
- 可选 LLM 功能：变更意图摘要、Learn 概念讲解与测验、Decisions 人工/agent 决策区分
- GitHub Action 无模型运行，标记变更可能破坏的调用与引用

## 适用场景

- 合并 PR 前检查函数签名变更是否遗漏调用方更新
- 通过变更前后版本对比理解一个改动实际改变了什么行为
- 让 AI 讲解变更依赖的概念并在合并前自测理解程度
- 为仓库 PR 自动标记可能被破坏的调用与引用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: perspica is a local code review tool for Git. It identifies what changed in the code and follows the calls between c
> L13: It runs in your terminal or browser and doesn't need an LLM or API key.
> L76: ## Optional LLM features

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/perspica 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 41 --> 47
    line [42, 43, 42, 44, 46, 46]
```

2026-11-25 42 → 2026-12-24 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2e51fc763ab1` · [字段定义](../../DATASET.md)*
