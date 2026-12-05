# PurrPod/purrcat

⭐ 100 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/PurrPod/purrcat) · [官网](https://purrpod.github.io/) · 个人维护

**面向开发者的可定制 Agent 基础框架**

PurrCat 是一个以信息论为设计理念的 Agent 基础框架，提供 Electron 桌面应用与端口 8000 的 API。核心机制包括：UI 插件架构作为交互通道、yaml 配置的 DAG 工作流编排 Agent Loop、多层混合记忆、共享上下文的 SubAgent。支持插件扩展（skill/ui-plugin/mcp/agentloop 等），兼容 MCP server 与 Agent Skills 格式；带自演化系统（自动生成技能并评估）与 Docker 沙箱隔离执行。README 建议从源码安装以跟进迭代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- yaml 可配置的 DAG 工作流与 Agent Loop 编排
- 兼容 MCP server 与 Agent Skills 格式技能，内置插件市场
- Agent 在 Docker 容器沙箱中执行命令与操作文件
- 按需向量检索工具与技能以保持长会话缓存命中

## 适用场景

- 以插件化方式定制自己的 Agent 工作流与交互界面
- 让 Agent 自动生成、评估并迭代自身技能扩展
- 在沙箱环境中安全地让 Agent 执行命令与操作文件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An Agent foundation designed around information theory
> L7: **Build an Agent That Works Your Way**
> L100: PurrCat aims to be a customizable, extensible, and sustainably evolving Agent foundation.

## 星数曲线

```mermaid
xychart-beta
    title "PurrPod/purrcat 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-12-05"]
    y-axis "stars" 55 --> 104
    line [91, 59, 96, 98, 99, 100, 100]
```

2026-11-02 91 → 2026-12-05 100（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5eb23f5bc090` · [字段定义](../../DATASET.md)*
