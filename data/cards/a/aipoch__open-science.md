# aipoch/open-science

⭐ 5,036 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护 · 中文 README

**本地优先的 AI 科研工作台：可复现研究与 agent 工作流**

面向科研人员的桌面应用：将对话分支、文件版本、Notebook 记录与验证证据打包为可分享的 .science 研究包，接收方可只读追溯结果来源，也可生成带英文解说的 Research Film 并导出 HTML/MP4。内置 Agent 支持运行中纠正、技能市场与团队服务器，提供 MCP 工具与连接器、Python/R 执行环境。提供桌面安装包、独立 CLI（内置 Node.js）与 Web UI 三种形态，覆盖 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包可追溯图表到输入，支持只读导入与 Fork
- Research Film 从会话记录生成，可下载 HTML 播放器或导出 MP4
- 通过本地 stdio MCP 服务器（core/research/literature 三组）接入外部 agent
- 支持技能市场、团队服务器与运行中纠正 Agent

## 适用场景

- 分享可追溯证据的科研成果给合作者复现
- 让外部 agent 通过 MCP 查询和操作科研工作台
- 科研流程中运行 Python/R 并留存可复现工件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,
> L127: 2. Attach files, select a model and approval mode, then send the task. Use `@` to reference project files or `/` t

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4978 --> 5662
    line [5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5036]
```

2026-11-08 5,494 → 2026-12-08 5,036（-458）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8cec2c98b968` · [字段定义](../../DATASET.md)*
