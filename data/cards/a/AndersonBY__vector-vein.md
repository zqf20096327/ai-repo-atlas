# AndersonBY/vector-vein

⭐ 938 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/AndersonBY/vector-vein) · [官网](https://vectorvein.ai) · 个人维护 · 中文 README

**本地桌面端：给日常工作者无代码搭建 AI 任务 Agent 与可视化工作流**

一个本地桌面应用，将自主任务 Agent 与可视化工作流整合在同一工作区：Agent 可在项目文件夹边界内搜索、读写文件并多步执行任务；固定流程则以节点图方式编排，支持多 Sheet Excel 读取、JSON Schema 校验、导出 xlsx/docx/png。内置层级知识库（本地 Qdrant 向量索引+全文检索）与本地 embedding/rerank 预设，支持 SKILL.md 技能导入、MCP 服务器接入、把工作流挂载为 Agent 工具，以及可视化定时调度、本地 HTTP API 与无头 CLI 运行。提供 Windows/macOS/Linux 免安装包，源码构建需 Python 3.14、Node.js 22 与 pnpm 11；许可证仅限非商业研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务 Agent 工作台：项目文件夹分组、对话与多标签工作区并排、可切换模型与审批模式
- 层级知识库使用内置本地 Qdrant 索引与全文检索，含本地 Vekai embedding/rerank 一键预设
- 支持 Skills（SKILL.md）、MCP 服务器、工作流挂载为 Agent 工具三种扩展方式
- 可视化定时调度、本地 HTTP API（127.0.0.1:8787）与 VectorVeinCLI 无头执行

## 适用场景

- 让 Agent 读取本地文件夹与知识库，生成带引用的渠道复盘报告
- 把固定批处理流程做成节点图工作流，批量导出 Excel/Word 文档
- 用可视化调度器每天/每周自动运行巡检或汇总任务
- 接入 MCP 服务器和已有技能包扩展 Agent 能力

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L7: **A local desktop application for Task Agents and visual workflows.**
> L9: Everyday work rarely lives in a single file. You often need to read across local project folders, cross-check rules 
> L70: 2. **Configure a Model**: Open **Settings** in the top-right corner, add a cloud API endpoint (OpenAI, Anthropic, D

## 星数曲线

```mermaid
xychart-beta
    title "AndersonBY/vector-vein 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-21"]
    y-axis "stars" 937 --> 940
    line [939, 938, 938]
```

2026-11-21 939 → 2026-12-21 938（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `734a9f803010` · [字段定义](../../DATASET.md)*
