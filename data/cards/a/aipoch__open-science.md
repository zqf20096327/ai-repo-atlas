# aipoch/open-science

⭐ 5,591 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**本地优先的 AI 科研工作台：文献、数据分析与可复现研究**

面向科研人员的桌面 AI 研究工作台，支持文献筛选、Python/R Notebook 数据分析、结果溯源（Provenance）与可复现研究。核心机制包括：可分享的 .science 研究包（含对话分支、文件版本与验证记录）、Research Film 演示导出（HTML/MP4）、MCP 服务器（core/research/literature）供外部 agent 接入，以及可扩展的技能与数据连接器市场。桌面安装包覆盖 macOS/Windows/Linux，另提供独立 CLI 与 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包导出与只读溯源记录，接收方可 Fork 继续研究
- MCP 三组服务器（Core/Research/Literature）供 30+ 种 agent 客户端接入
- 内置 Python/R Notebook 执行与文件版本/执行历史溯源
- 模型后端灵活配置：云端网关与本地预设（Ollama/LM Studio/llama.cpp/vLLM）

## 适用场景

- 从 Zotero 导入文献并按筛选条件审阅论文
- 在 Notebook 中运行 Python/R 并核查结果证据
- 把研究过程打包给同事复现或检查
- 让外部 agent 通过 MCP 操作研究工作流

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,
> L214: |Review literature|Import references from Zotero, screen papers against your criteria, and open the source PDFs to

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 5332 --> 5614
    line [5373, 5387, 5390, 5396, 5401, 5409, 5414, 5355, 5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591]
```

2026-10-27 5,373 → 2026-11-29 5,591（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `69bf991eece0` · [字段定义](../../DATASET.md)*
