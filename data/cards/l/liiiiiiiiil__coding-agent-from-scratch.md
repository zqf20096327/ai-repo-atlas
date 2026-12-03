# liiiiiiiiil/coding-agent-from-scratch

⭐ 106 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/liiiiiiiiil/coding-agent-from-scratch) · 个人维护 · 中文 README

**教程仓库：教开发者用纯 Python 从零搭建编程 Agent**

以课程形式组织的教程项目，主线 v0.53 共 53 课，从最小 agent loop 起步，按 Git tag 分阶段逐步加入工具调用、权限闸门、上下文裁剪与压缩、可靠执行与修复循环、子代理委派、MCP/Skills 接入和任务评测。核心 LLM 调用与 agent loop 只用 Python 标准库，外围交互为可选依赖；每课提供源码、diff 与设计取舍记录。要求 Python 3.10+、Git 及一个 OpenAI Chat Completions 协议兼容的模型服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 课按 Git tag 组织，每课聚焦一个核心概念且 diff 可追溯
- 核心实现只用 Python 标准库
- 覆盖权限闸门、上下文压缩、崩溃恢复、子代理委派与评测链路
- 支持 MCP 客户端与本地 Skills 按需加载

## 适用场景

- 想理解 LLM agent 内部工作机制的开发者按课程逐步实现
- 参考其权限、上下文管理和可靠执行的设计取舍
- 通过评测链路对比不同版本 Agent 的能力收益

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: ### 逐步生长的编程 Agent：使用 Python 从零开始构建一个能干活的 AI Agent
> L13: 适合想用 Python 标准库理解 LLM agent 如何运行的开发者。每课聚焦一个版本相对上一版新增的核心概念，源码、diff 和设计取舍都可追溯。
> L15: **当前状态**：主线版本为 `v0.53`，最新课程为第 53 课：回归比较与能力收益验证。离线自测已完成，真实模型评测尚未完成；详情见评测状态和阶段十四计划。教程以默认分支 `docs/tutorials/` 为准；运行某课时

## 星数曲线

```mermaid
xychart-beta
    title "liiiiiiiiil/coding-agent-from-scratch 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03"]
    y-axis "stars" 84 --> 108
    line [98, 86, 100, 101, 102, 103, 104, 105, 106, 106]
```

2026-10-31 98 → 2026-12-03 106（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b5b662156e8f` · [字段定义](../../DATASET.md)*
