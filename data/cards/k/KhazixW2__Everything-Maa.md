# KhazixW2/Everything-Maa

⭐ 21 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/KhazixW2/Everything-Maa) · 个人维护 · 中文 README

**面向 MaaFramework 自动化开发的 AI skills 与 MCP 工具集**

Everything Maa 为 MaaFramework 项目提供 13 个规范化 AI skills、MCP 配置与 Node.js 安装器，覆盖工作流编排、项目创建与发现、Project Interface 维护、Pipeline 编写/生成/测试、节点图谱、历史审计与官方知识路由。支持四种固定 profile（skills-only/core/authoring/full），可安装到 Claude Code 或 Codex，也可通过自托管 marketplace 安装原生插件；卸载时按哈希记录保留用户修改。运行需 Python 3.10+ 与 Node.js 18+，MCP 与部分 CLI 依赖 uvx/npx。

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

- 13 个 Maa skills：工作流编译、Pipeline 生成/审查/测试/诊断、历史审计
- npm 安装器支持 4 种版本化 profile 与项目级/用户级安装
- 可安装为 Claude Code / Codex 原生插件，并配置 MaaMCP 等 MCP 服务器
- 卸载按哈希记录仅删除自身写入内容，保留用户修改

## 适用场景

- 为 MaaFramework 游戏自动化项目编写和验证 Pipeline
- 将模糊自动化需求编译为端到端 Maa 工作流
- 对失败任务做只读诊断并定位失败责任方
- 从 Git 历史学习项目 Pipeline 与 Custom 约定

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Everything Maa 是一个严格面向 MaaFramework 项目的 AI skills 工具集。核心范围包括从意图到工作流的编排、项目创建与发现、Project Interface 维护、Pipeline 编写与生成、选
> L54: |`maa-workflow-build`|将模糊自动化需求编译为可验证的端到端 Maa 工作流。|
> L58: |`maa-wiki`|将 MaaFramework 知识问题和其它 Maa skills 路由到权威官方文档、schema、API、binding、release 与语义变化。|

## 星数曲线

```mermaid
xychart-beta
    title "KhazixW2/Everything-Maa 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-12", "2026-12-21"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-22 19 → 2026-12-21 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5a1056f4d8c8` · [字段定义](../../DATASET.md)*
