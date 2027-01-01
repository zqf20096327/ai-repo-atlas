# AutonomOps/OpenDevv

⭐ 81 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/AutonomOps/OpenDevv) · 组织维护

**面向开发者的开源个人 AI 软件工程师工作区**

在 Chrome/Electron 中运行的开发者工作区，将 AI 编码代理、可查询的代码图谱和 PR 评审整合在一起：Ask Code 基于仓库图谱溯源函数引用，AI Coding 提供计划/逐项批准/自动三种执行模式并带审批与撤销，CodeHawk AI 对 diff 与 PR 做评审。支持通过 API key、订阅、托管端点接入模型，包括 Ollama、llama.cpp、LM Studio 等本地推理服务器实现离线工作。需 Node.js 22.13+；提供 CLI 与 MCP 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码图谱查询（Ask Code）带引用溯源与推断连接标注
- AI Coding 三种模式：Plan/Ask/Auto，编辑需审批且可撤销
- 支持 Ollama/llama.cpp/LM Studio 本地推理离线运行
- 提供 CLI（graph/review 命令）与 MCP stdio 集成

## 适用场景

- 让 AI 代理修复 bug 并走通测试到 PR 的完整流程
- 用代码图谱追查函数调用关系并核查推断连接
- 在本地模型上离线进行代码编辑与评审
- 对提交 diff 做变更影响检查与测试验证

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **AI coding, a searchable code graph and pull request review in one workspace.** OpenDevv runs in Chrome and Electro
> L117: Choose **Connect a model** in the workspace. Pick a connection method, select your provider and enter a model ID.
> L132: 1. Install a local inference server such as Ollama, llama.cpp or LM Studio. Download a model that fits your machin

## 星数曲线

```mermaid
xychart-beta
    title "AutonomOps/OpenDevv 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2027-01-01"]
    y-axis "stars" 79 --> 84
    line [80, 81, 83, 82, 81, 81]
```

2026-12-19 80 → 2027-01-01 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `13845f80181c` · [字段定义](../../DATASET.md)*
