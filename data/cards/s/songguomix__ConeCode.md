# songguomix/ConeCode

⭐ 42 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/songguomix/ConeCode) · [官网](https://github.com/songguomix/ConeCode/releases/latest) · 个人维护 · 中文 README

**AI 编程智能体的桌面工作台：集成聊天、编辑器与受限 RSI**

基于 Electron/React/TypeScript 的跨平台桌面 AI 编程工作区，将多模型聊天、文件树、代码编辑器、集成终端、Git 变更审查与 worktree、浏览器预览、MCP 服务器接入和手机远程访问整合在单一应用中。提供四种 agent 模式（Standard/Goal/Orchestrate/RSI），其核心机制是有边界、以证据驱动的 RSI：冻结目标向量与指标、外部验证命令级联、单 episode 单模块修改、显式停止条件。面向需要与编码 agent 协作完成软件开发任务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 agent 模式：Standard/Goal/Orchestrate/RSI，其中 RSI 以冻结指标与外部验证命令为边界
- 42 个内置 agent 工具，MCP 与 DSH 插件工具自动桥接进同一工具集
- 五层项目隔离长期记忆，支持 CJK BM25 搜索、Google Drive 同步与可选端到端加密
- 17 个内置斜杠命令与自定义项目命令

## 适用场景

- 在一个桌面应用内完成与编码 agent 的对话、文件编辑与终端操作
- 用 RSI 模式按可测指标迭代改进已有代码库
- 通过 Git diff 审查与批量审批控制 agent 的文件改动
- 接入 MCP 服务器与 DSH 插件扩展 agent 工具能力

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: ConeCode is a cross-platform desktop AI coding workspace built with **Electron, React, TypeScript, Vite, Tailwind CS
> L17: - **Four agent modes**: Standard for one-off tasks, Goal for long measurable deliverables, Orchestrate for conducto
> L34: |**RSI**|Bounded, evidence-driven improvement loop over frozen metrics|When iterative, measured improvement itself 

## 星数曲线

```mermaid
xychart-beta
    title "songguomix/ConeCode 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-28"]
    y-axis "stars" 32 --> 43
    line [33, 40, 41, 42, 42]
```

2026-11-29 33 → 2026-12-28 42（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `714486d01b62` · [字段定义](../../DATASET.md)*
