# rojim666/SztuCode

⭐ 110 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/rojim666/SztuCode) · [官网](https://rojim666.github.io/SztuCode/) · 组织维护 · 中文 README

**面向高校学生的开源全场景办公/编程智能体实验项目**

以 daemon/client 分离架构实现的办公与编程智能体工程：提供 TypeScript 与 Python 双运行时，覆盖 Agent Loop、ReAct 多步推理、工具调用、四级权限模式、会话持久化、上下文压缩、MCP/Skills 扩展与多 Agent DAG 编排；桌面端（Tauri 2 + Vue 3）内置 Word/Excel/PPT/PDF 办公插件。项目定位为高校学生的实验性学习场地，通过真实代码讲解智能体工程细节，并支持 Issue→PR 参与协作。项目处于 0.x 阶段，接口可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TypeScript 与 Python 双运行时镜像实现，可并行安装运行
- 四级权限模式（normal/plan/accept_edits/auto）与范围升级留痕
- 内置 Word/Excel/PPT/PDF 办公插件与浏览器操控、图片生成场景
- Planner→Coder/Tester/Reviewer 多 Agent 工作流与 SWE-bench 适配评测

## 适用场景

- 通过真实代码学习 Agent Loop、工具调用与权限系统的工程实现
- 让智能体处理文档撰写、表格公式、PPT 生成等办公任务
- 在校园环境中跑通第一个智能体编程任务并参与开源协作

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4: > 面向高校的开源全场景办公智能体实验性场地：代码、文档、表格、幻灯片、浏览器，都是智能体的工作台。
> L27: SztuCode 不只面向代码仓库。作为**全场景办公智能体**，它的工作台覆盖高校学习与日常办公的完整链路：撰写与审阅 Word 文档、处理 Excel 表格与公式、生成汇报 PPT、解析 PDF 资料、操控浏览器检索信息、生成
> L138: |Agent Runtime|基于 ReAct 的多步推理、工具调用、结果回填和终止控制；Python 版支持工具并发执行（默认 4），TS 版为串行|

## 星数曲线

```mermaid
xychart-beta
    title "rojim666/SztuCode 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-11-08", "2026-11-28"]
    y-axis "stars" 108 --> 111
    line [109, 110, 109, 110, 110]
```

2026-10-26 109 → 2026-11-28 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6f741269aa7b` · [字段定义](../../DATASET.md)*
