# PurrPod/purrcat

⭐ 101 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/PurrPod/purrcat) · [官网](https://purrpod.github.io/) · 组织维护 · 中文 README

**面向开发者的可定制可扩展 Agent 基础框架**

以信息论为设计理念的 Agent 基础框架：任务信息通过 UI 插件、yaml 编排的 DAG 工作流与多层混合记忆进入并流转于 Agent Loop；能力、流程与界面均以插件机制扩展，兼容 MCP 服务器与 Agent Skills 格式技能，可经内置市场安装。内置进化工厂可让 Agent 自建插件并通过评估器校验；执行环境隔离在 Docker 沙箱中。提供脚本一键安装与 Electron 桌面应用，注册全局 purrcat 命令；macOS/Linux 测试覆盖较 Windows 有限。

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

- yaml 编排 DAG 工作流与 Agent Loop，支持按需信息注入
- 插件生态兼容 MCP 服务器与 Agent Skills 格式，内置市场安装
- 进化工厂生成技能并附带 SKILL.md 与 evals.json 评估集校验
- Agent 在专用 Docker 沙箱内执行，主机文件访问受允许/拒绝列表约束

## 适用场景

- 按自身工作流定制 Agent 的执行流程与信息注入时机
- 为 Agent 安装/自建技能与 MCP 工具并做评估迭代
- 在沙箱环境中让 Agent 长期自主执行任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Build an Agent That Works Your Way**
> L100: PurrCat aims to be a customizable, extensible, and sustainably evolving Agent foundation.

## 星数曲线

```mermaid
xychart-beta
    title "PurrPod/purrcat 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-11-18", "2026-12-07", "2026-12-08"]
    y-axis "stars" 95 --> 102
    line [96, 98, 99, 100, 101, 101]
```

2026-11-08 96 → 2026-12-08 101（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5ac884b09a3e` · [字段定义](../../DATASET.md)*
